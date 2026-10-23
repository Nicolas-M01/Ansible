>🔵 Le serveur Ansible permet d’administrer de manière centralisée, automatisée et sécurisée un ensemble de machines Linux et Windows à distance.  
Ansible fonctionne selon une architecture sans agent : aucun agent Ansible spécifique n’a besoin d’être installé sur les machines administrées.  
>Le serveur Ansible se connecte directement aux systèmes distants en utilisant principalement :  
>- SSH pour l’administration des machines Linux ;  
>- WinRM pour l’administration des machines Windows. 

> Les actions à réaliser sont définies dans des playbooks YAML, ce qui permet d’automatiser et de reproduire facilement des opérations telles que la mise à jour des systèmes, la configuration des serveurs, le déploiement de logiciels ou encore l’application de paramètres de sécurité.  
>L’utilisation de comptes dédiés, de clés SSH, de >WinRM en HTTPS et d’Ansible Vault pour protéger les >informations sensibles permet également de sécuriser l’administration à distance.  

### 1) Prérequis

**Machines sur le même réseau**  
SSH client côté serveur Ansible.  
SSH serveur côté client.  

#### Côté serveur
* `apt install ansible` : Installer les paquets Ansible  
* `cd /etc`, `mkdir ansible`  
* `apt install openssh-client`, `systemctl daemon-reload`, `systemctl enable ssh`, `systemctl start ssh`, `systemctl status ssh` : install et lancement du service SSH client.  
* `sudo apt install sshpass -y` : Outil qui permet de fournir un mot de passe SSH automatiquement dans un script. (Par défaut, Ansible se connecte aux serveurs en SSH avec des clés SSH (méthode recommandée). Mais si les machines distantes utilisent un mot de passe SSH, Ansible ne peut pas l’envoyer automatiquement sans outil supplémentaire.
➡️ sshpass permet à Ansible d’envoyer le mot de passe automatiquement.)  

**Machine Cliente :**  
* `apt install openssh-server`, `systemctl daemon-reload`, `systemctl start sshd`, `systemctl status sshd` : install serveur SSH, lancement...  
* Il faut au préalable avoir un user dans le groupe "sudo".  












