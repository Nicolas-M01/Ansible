Le serveur Ansible permet d’administrer de manière centralisée, automatisée et sécurisée un ensemble de machines Linux et Windows à distance.  
Ansible fonctionne selon une architecture sans agent : aucun agent Ansible spécifique n’a besoin d’être installé sur les machines administrées.  
Le serveur Ansible se connecte directement aux systèmes distants en utilisant principalement :  
SSH pour l’administration des machines Linux ;  
WinRM pour l’administration des machines Windows.  
Les actions à réaliser sont définies dans des playbooks YAML, ce qui permet d’automatiser et de reproduire facilement des opérations telles que la mise à jour des systèmes, la configuration des serveurs, le déploiement de logiciels ou encore l’application de paramètres de sécurité.  
L’utilisation de comptes dédiés, de clés SSH, de WinRM en HTTPS et d’Ansible Vault pour protéger les informations sensibles permet également de sécuriser l’administration à distance.  
