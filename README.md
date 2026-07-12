# Serveur web Linux sécurisé - Debian 13

Projet perso pour m'entraîner sur Linux, parce qu'en entreprise on retrouve presque toujours du Windows ET du Linux côte à côte.

L'idée : monter un serveur web sous Debian et le sécuriser correctement, comme un vrai serveur d'entreprise. Le tout en ligne de commande, sans interface graphique, comme le sont la plupart des serveurs.

## Ce que j'ai utilisé

- VirtualBox pour la virtualisation
- Debian 13 (version serveur, sans bureau graphique)
- Apache pour le serveur web
- UFW pour le pare-feu
- fail2ban pour la protection contre les attaques

Serveur : SRV-WEB01

## Pourquoi pas d'interface graphique

J'ai volontairement installé Debian sans environnement de bureau. Un serveur n'en a pas besoin : ça le rend plus léger et plus sécurisé (moins de logiciels installés = moins de failles possibles). C'est comme ça que fonctionnent la majorité des serveurs en entreprise, tout se gère en ligne de commande.

## Les étapes

1. **Installation de Debian** : install en mode serveur, sans bureau. J'ai coché seulement "serveur web" et "serveur SSH" pendant l'installation.

2. **Mise à jour du système** : mise à jour de tous les paquets pour avoir les derniers correctifs de sécurité.

3. **Serveur web** : Apache était installé et fonctionnel. J'ai vérifié que la page s'affichait bien depuis mon navigateur en passant par une redirection de port dans VirtualBox.

4. **Sécurisation**, la partie la plus importante :
   - **Pare-feu (UFW)** : tout bloqué par défaut, puis j'ai autorisé seulement le web et SSH.
   - **SSH durci** : j'ai interdit la connexion directe du compte root à distance (PermitRootLogin no). On se connecte avec un compte normal, puis on passe root une fois à l'intérieur.
   - **fail2ban** : il surveille les tentatives de connexion et bannit automatiquement les adresses qui essaient de forcer le mot de passe.

## Captures

Les captures des différentes étapes sont dans le dossier captures.

## Ce que ça m'a appris

- installer un serveur Linux (Debian) en mode serveur
- travailler en ligne de commande
- gérer un serveur web Apache
- configurer un pare-feu (UFW)
- sécuriser l'accès SSH
- mettre en place fail2ban contre les attaques par force brute
- comprendre la logique de la redirection de port

C'est le deuxième d'une série de projets où j'apprends à administrer des serveurs Windows et Linux. Le fait de maîtriser les deux est important pour un poste en systèmes et réseaux.
