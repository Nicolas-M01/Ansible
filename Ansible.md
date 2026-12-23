>🔵 Le serveur Ansible permet d’administrer de manière centralisée, automatisée et sécurisée un ensemble de machines Linux et Windows à distance.  
Ansible fonctionne selon une architecture sans agent : aucun agent Ansible spécifique n’a besoin d’être installé sur les machines administrées.  
>Le serveur Ansible se connecte directement aux systèmes distants en utilisant principalement :  
>- SSH pour l’administration des machines Linux ;  
>- WinRM pour l’administration des machines Windows. 

> Les actions à réaliser sont définies dans des playbooks YAML, ce qui permet d’automatiser et de reproduire facilement des opérations telles que la mise à jour des systèmes, la configuration des serveurs, le déploiement de logiciels ou encore l’application de paramètres de sécurité.  
>L’utilisation de comptes dédiés, de clés SSH, de WinRM en HTTPS et d’Ansible Vault pour protéger les informations sensibles permet également de sécuriser l’administration à distance.  
---


## LINUX
---

### 1) Prérequis

**Les machines doivent pouvoir communiquer entre elles (même réseau ou routage fonctionnel entre les réseaux et règles de FW adaptées)**  


#### Côté serveur
***Machine Linux (Debian), GUI inutile***
* `apt install ansible` : Installer les paquets Ansible  
* `cd /etc`, `mkdir ansible`  
* `apt install openssh-client `: installation du client SSH permettant au serveur Ansible d'établir des connexions SSH vers les machines distantes.  
* `sudo apt install sshpass -y` : Outil qui permet de fournir un mot de passe SSH automatiquement dans un script. (Par défaut, Ansible se connecte aux serveurs en SSH avec des clés SSH (méthode recommandée). Mais si les machines distantes utilisent un mot de passe SSH, Ansible ne peut pas l’envoyer automatiquement sans outil supplémentaire.
➡️ sshpass permet à Ansible d’envoyer le mot de passe automatiquement.)  
* Générer une paire de clées asymétriques, par exemple pour le compte "admin-ansible" avec ED25519 :  
`ssh-keygen -t ed25519 -C "admin-ansible"`  
`ansible-galaxy collection install ansible.posix` : installation de la collection Ansible POSIX, nécessaire notamment pour utiliser le module ansible.posix.authorized_key permettant de déployer les clés publiques SSH sur les machines distantes.

**Machine Cliente :**  
* `apt install openssh-server`, `systemctl daemon-reload`, `systemctl start sshd`, `systemctl status sshd` : install serveur SSH, lancement...  
* Il faut au préalable avoir un user dans le groupe "sudo".  


### 2) Préparer l'inventaire
Créer un dossier `ansible` dans etc et y créer le fichier INI qui va rencencer toutes les machines :  
`mkdir ansible`, `nano inventory.ini`.  
On y crée des groupes et on intègre les machines dans ces groupes pour lancer les commandes sur un groupe de machines.

Exemple :  
```YML
[srv_linux_oracle]
SRV-01
SRV-02
SRV-03

[srv_prometheus]
SRV-PROM


[linux:children] # crée un groupe parent "linux" qui contient les sous groupes mentionnés dessous (Permet une gestion granulaire)
srv_linux_oracle
srv_prometheus

[linux:vars] # tous les serveurs Linux utiliseront par défaut le compte "ansible" pour se connecter 
ansible_user=ansible 

```

### 3) Définir le compte utilisé pour le bootstrap

Créer le fichier de variables du groupe :
`sudo nano /etc/ansible/group_vars/srv_linux_oracle.yml`

Ajouter :  
`ansible_user: nico` : avec le user pour la première fois qui doit avoir des droits sudo.

À ce stade, Ansible se connectera aux serveurs avec le compte existant "nico".  



### 4) Enregistrer les empreintes SSH des serveurs

Pour éviter d'avoir à se connecter manuellement ( ssh user@ip ) sur chaque serveur pour avoir l'empreinte de chaque machine qui se sotcke dans "~/.ssh/known_hosts", on peut automatiser l'opération avec un script Bash (ne pas oublier d'attribuer les droits d'exécution du script : chmod +x add_known_hosts.sh) :  

```bash
#!/bin/bash

# liste des serveurs
SERVERS=(
    "SRV01.nico.local"
    "SRV02.nico.local"
    "SRV03.nico.local"
    "SRV04.nico.local"
    "SRV05.nico.local"
)

# Boucle pour récupérer l'empreinte de chaque serveur grâce à ssh-keyscan
for SERVER in "${SERVERS[@]}"; do
    echo "=== $SERVER ==="
    ssh-keyscan -H "$SERVER" >> ~/.ssh/known_hosts
done
```

La commande `ssh-keyscan` permet de récupérer les clés publiques SSH des serveurs distants.  

### 5) Test de la communication Ansible (Ping ansible)

Une fois la machine intégrée dans l'inventaire on doit effectuer un ping Ansible qui sert à vérifier qu'Ansible peut administrer la machine distante.  

`ansible SRV-01.nico.local -i inventory.ini -m ping -e "ansible_user=glpi" -k` : si retour positif, retour en "vert" "SUCCESS".  

>* ansible : lance une commande Ansible ad hoc, c’est-à-dire une commande ponctuelle sans utiliser de playbook.

>* SRV-01.nico.local : hôte cible sur lequel Ansible doit exécuter la commande. Cet hôte doit être présent dans inventory.ini.

>* -i inventory.ini : indique le fichier d’inventaire à utiliser. L’inventaire contient les machines et les groupes de machines administrés par Ansible.

>* -m ping : utilise le module Ansible ping. Il vérifie qu’Ansible peut se connecter à la machine distante et y exécuter un module. Ce n’est pas un ping ICMP classique.

>* -e "ansible_user=glpi" : définit une extra variable et force Ansible à utiliser le compte glpi pour la connexion SSH. Cette option permet notamment d’écraser temporairement un ansible_user=ansible défini dans l’inventaire.

>* -k : équivalent de --ask-pass. Demande interactivement le mot de passe SSH du compte utilisé, ici glpi.


![alt text](<Images/Capture d'écran 2026-10-23 165535.png>)



### 6) Créer compte dédié Ansible

Une fois la communication validée avec le compte de bootstrap, l'objectif est de ne plus utiliser le compte personnel mais d'utiliser un compte dédié : `ansible`  

Créer dossier pour les playbooks : `mkdir playbooks`, puis créer un fichier YAML pour la création de l'utilisateur `nano user_ansible.yml`, explication en commentaires du script :

```yml
# Vérifier syntaxe : ansible-playbook -i inventory.ini playbooks/user_ansible.yml --syntax-check (attendu : playbook: playbooks/user_ansible.yml)
# Action : Pour tous les hosts Linux, crée le user "ansible" en adaptant le groupe d'administration selon l'OS (Debian ou Red Hat),
# puis crée un fichier avec la commande qui permet au user "ansible" de ne pas avoir besoin de taper son mot de passe sudo,
# puis copie la clé publique du serveur ansible vers les "authorized_keys" du compte ansible
# pour pouvoir se connecter plus tard en SSH automatiquement avec les clés.

---
- name: Creation utilisateur (ansible) et configuration SSH
  hosts: linux
  become: yes

  tasks:


    # ============================================================
    # CREATION DU COMPTE
    # ============================================================
    - name: Creer utilisateur ansible sur Debian
      ansible.builtin.user:
        name: ansible
        shell: /bin/bash
        groups: sudo
        append: yes
        create_home: yes
        state: present
      when: ansible_facts['os_family'] == "Debian"


    - name: Creer utilisateur ansible sur Oracle Linux
      ansible.builtin.user:
        name: ansible
        shell: /bin/bash
        groups: wheel
        append: yes
        create_home: yes
        state: present
      when: ansible_facts['os_family'] == "RedHat"



    # ============================================================
    # SUDO SANS MOT DE PASSE
    # ============================================================
    - name: Autoriser ansible a utiliser sudo sans mot de passe
      ansible.builtin.copy:
        dest: /etc/sudoers.d/ansible
        content: "ansible ALL=(ALL) NOPASSWD: ALL\n"
        owner: root
        group: root
        mode: '0440'
        validate: '/usr/sbin/visudo -cf %s'


    # ============================================================
    # CLE SSH
    # ============================================================
    - name: Ajouter la cle publique SSH pour ansible
      ansible.posix.authorized_key:
        user: ansible
        state: present
        key: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"
```

> **💡 Commande :  
`ansible-playbook -l SRV_FQDN -i inventory.ini playbooks/user_ansible.yml -e "ansible_user=user" -k -K`**  

 #### `✅ Résultat ✅ :`  

![alt text](<Images/Capture d'écran 2026-10-26 144036.png>)
> 💡Ici la commande a effectué les changements et a évité la création du user adapté pour Oracle Linux, la détection automatique d'OS a fonctionné.  


### 7) Mise à jour automatique des paquets Linux

Un playbook est créé pour le update + upgrade sur les serveurs Debian et dérivés dans `playbooks/update_srv_debian.yml` :  

```yml
---
# ============================================================
# MISE A JOUR DES SERVEURS DEBIAN
# ============================================================

- name: Mise à jour des serveurs Debian

  # Cible tous les serveurs présents dans le groupe [srv_debian]
  # du fichier inventory.ini
  hosts: srv_debian

  # Exécute les tâches avec les privilèges root via sudo
  # Le compte "ansible" possède NOPASSWD, donc pas besoin de -K
  become: true

  tasks:

    # ============================================================
    # MISE A JOUR DU CACHE APT
    # ============================================================

    # Équivalent à : apt update
    # Actualise la liste des paquets disponibles dans les dépôts
    - name: Mettre à jour le cache APT
      ansible.builtin.apt:
        update_cache: true


    # ============================================================
    # MISE A JOUR DES PAQUETS
    # ============================================================

    # Met à jour les paquets déjà installés lorsqu'une nouvelle
    # version est disponible
    # Équivalent à : apt upgrade
    - name: Mettre à jour les paquets
      ansible.builtin.apt:
        upgrade: yes
```

La commande est ensuite lancée avec simplement `ansible-playbook -i inventory.ini playbooks/update_srv_debian.yml` : La variable d'environnement définit le compte user "ansible" de manière sytématique, et le filtrage des machines est défini dans "hosts". Les clés asymétriques permettens de ne pas taper `-k`, et le "NOPASSWD" permet de ne pas taper `-K` pour passer root.    

 #### `✅ Résultat ✅ :`  

![alt text](<Images/Capture d'écran 2026-10-26 145639.png>)

---


## WINDOWS
---

Concernant la gestion des équipements Windows, il est possible de les manager par OpenSSH ou WinRM.  
> 💡 OpenSSH : Idéal pour des labs avec peu de machines.  
> 💡 WinRM : Idéal entreprise et environnement AD.  
Ici nous mettons en place un environnement WinRM pour gérer les serveurs Windows Server (et après avec des machines clientes Win 10/11).  

Sur les WIndows server, WinRM est installé et activé par défaut : port 5985 ouvert, ce qui permet de communiquer avec ansible dans notre cas.  


### 1) Prérequis
#### 1- Installation des dépendances WinRM et Kerberos.  
Ces dépendances sont nécessaires à WinRM et Kerberos.  
`sudo apt install krb5-user python3-winrm python3-gssapi python3-requests-kerberos`  

#### 2- Installation des dépendances WinRM et Kerberos.  
Et la collection Ansible Windows :  
`ansible-galaxy collection install ansible.windows`  
(Si Ansible fonctionne dans un venv Python, installer également les dépendances Python dans celui-ci).  

#### 3- Configuration du fichier /etc/krb5.conf.  
`sudo nano /etc/krb5.conf`  
```INI
[libdefaults]
    default_realm = NICO.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = true

[domain_realm]
    .nico.local = NICO.LOCAL
    nico.local = NICO.LOCAL
```

### 2) Préparation du inventory.ini
Il est nécessaire de préparer les groupes et les variables comme pour la partie linux, dans `inventory.ini`.  

```ini
# =====================================
# SERVEURS WINDOWS
# =====================================

[srv_windows:children]
srv_windows_dc
srv_windows_members

[srv_windows_dc] 
srv-dc1
srv-dc2

[srv_windows_members]
srv-win1
srv-win2

[srv_windows:vars]
ansible_connection=winrm
ansible_port=5985
ansible_winrm_transport=kerberos
ansible_winrm_kinit_mode=manual
ansible_user=ansible@nico.local


```

### 3) Utilisateur "ansible" dédié et groupe de sécurité

Création d'un utilisateur dédié "ansible" dans l'AD juste membre du domaine.  

Création d'un groupe de sécurité et y ajouter notre compte "ansible".  
Cela permet de pouvoir modifier ou ajouter à l'avenir des users sans modifier les GPO...  



### 4) GPO ajout du groupe de sécu dans les admins locaux de tous les serveurs à contrôler

⚠️ Cette GPO concerne uniquement les serveurs membres du domaine. Les contrôleurs de domaine ne disposent pas de groupes locaux indépendants et nécessitent une gestion spécifique des droits d'administration.  
Créer une GPO pour ajouter notre groupe de sécurité au groupe des administrateurs locaux sur les server Windows à administrer.  

Ici, la GPO à appliquer à l'OU des serveurs à intégrer (Ici j'ai filtré avec un ciblage sur une seule machine de l'OU pour faire mon test) :  

![alt text](<Images/Capture d'écran 2026-11-27 153719.png>)

Cette GPO va ajouter le groupe de sécurité "GG_Ansible_Admins" aux groupes des admin locaux des servers de l'OU (si pas de ciblage par nom DNS).  


### 5) Test de conectivité du compte de service en Kerberos


Générer un ticket TGT :  

![alt text](<Images/Capture d'écran 2026-11-27 171044.png>)

Le retour est un succès : Ping/Pong  

![alt text](<Images/Capture d'écran 2026-11-27 171026.png>)

Le `ansible_winrm_kinit_mode=manual` permet dans un premier temps de connecter le compte en générant manuellement notre ticket Kerkeros avec `kinit ansible@nico.local`, puis de voir l'obtention du ticket avec `klist`.  



### 6) GPO de restictions sur le compte de service "ansible"

L'objectif est que le compte ansible :  

- Ne puisse pas ouvrir une session sur le bureau Windows.  
- Ne puisse pas se connecter en RDP.  
- Puisse toujours administrer les serveurs via WinRM et Kerberos.  


![alt text](<Images/Capture d'écran 2026-11-27 174457.png>)

Une fois la GPO appliquée à l'OU de la machine, retester un ping ansible. Normalement ça doit toujours être en vert !  


### 7) Sécurisation et automatisation du compte "ansible" avec **keytab**

L'ajout du compte dans le groupe AD "Protected Users" permet de bloquer NTLM et forcer Kerberos, mais il va falloir automatiser et sécuriser tout ça...  

**Génération du fichier keytab** : Depuis un contrôleur de domaine, ouvrir PowerShell en administrateur :  
```powershell
ktpass /out C:\Temp\ansible.keytab /princ ansible@NICO.LOCAL /mapuser NICO\ansible /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL /pass *
```
Le mot de passe du compte sera demandé.  

Transférer ensuite le fichier de manière sécurisée sur le serveur Ansible dans /etc/ansible/kerberos/, puis protéger son accès :  
```bash
sudo chown admin-ansible:admin-ansible /etc/ansible/kerberos/ansible.keytab
sudo chmod 600 /etc/ansible/kerberos/ansible.keytab
```

#### 1. Script de génération du ticket Kerberos

Fichier : `/etc/ansible/kerberos/kinit_ansible.sh`

```bash
#!/bin/bash
set -e

# Supprime l'ancien ticket Kerberos si présent
kdestroy 2>/dev/null || true

# Génère un nouveau ticket avec le keytab
kinit -k -t /etc/ansible/kerberos/ansible.keytab ansible@nico.local
```

#### 2. Générer un ticket Kerberos

```bash
/etc/ansible/kerberos/kinit_ansible.sh
```

Le script supprime l'ancien ticket et en génère un nouveau, sans demander de mot de passe.

#### 3. Vérifier le ticket

```bash
klist
```

Permet de vérifier le compte utilisé et la date d'expiration du ticket.

#### 4. Exécuter un playbook Windows

```bash
ansible-playbook -i /etc/ansible/inventory.ini \
  /etc/ansible/playbooks/Windows/test_windows.yml \
  -l test-ansible-winserv.spiservices.fr
```

Ansible utilise automatiquement le ticket Kerberos du cache par défaut.

#### 5. Supprimer le ticket (facultatif)

```bash
kdestroy
```

Supprime le ticket Kerberos après utilisation.

---

##### À retenir

- `kinit` : génère un ticket Kerberos.
- `klist` : affiche les tickets et leur validité.
- `kdestroy` : supprime les tickets.
- **Keytab** : permet l'authentification sans saisir de mot de passe.
- **Durée de validité** : 4 heures dans la configuration testée.

**Utilisation quotidienne :**

```bash
# Générer le ticket
/etc/ansible/kerberos/kinit_ansible.sh

# Lancer le playbook
ansible-playbook -i /etc/ansible/inventory.ini \
  /etc/ansible/playbooks/Windows/test_windows.yml
```

**Prérequis :** le terminal doit utiliser le cache Kerberos par défaut. Le keytab doit rester protégé (permissions `600`) et ne jamais être publié sur GitHub.

**Résultat :** Ansible peut s'authentifier sur Windows via Kerberos AES256 sans saisie de mot de passe, grâce au keytab.


Exemple de playbook Windows à tester sans risque et qui permet de voir si Ansible peut exécuter du code powershell à distance de manière automatisé :  

```YAML
---
- name: Test administration Windows
  hosts: srv_windows
  gather_facts: false

  tasks:
    - name: Recuperer le nom du serveur et utilisateur
      ansible.windows.win_powershell:
        script: |
          hostname
          whoami
      register: resultat
      changed_when: false

    - name: Afficher le resultat
      ansible.builtin.debug:
        var: resultat.output
```


---
## 😸😸😸



