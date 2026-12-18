# REALISATION D'UNE CAMPAGNE DE PHISHING AVEC GOPHISH

**Objectif :** Ce projet a pour but de mettre sur pied un serveur de phishing. Ce serveur nous permettra de créer des campagnes, des templates de mail, création de landing pages et bien d'autres. 


### I- PERIMETRE 
Ce projet ce structure en plusieurs partie. Il vise la simulation d'une campagne de phishing ayant pour finalité la sensibilisation des utilisateurs sur certaines menaces cybernétique. 

<p align="center">
  <img src="./images/gophish_administration.png" width="100%">
</p>


### II- PREREQUIS
Bien que ce readme a pour but de donner des indications sur comment le reproduire, ainsi que les commentaires dans les fichiers yaml (.yml) qui vise à faciliter la compréhension. Il est important que vous ayez des notions en **containeurisation, orchestration de container, langage yml,  etc**. Il faut aussi avoir installé et configuré sur une **VM/VPS/VDS** Linux le necessaire suivant :
- Docker et Docker compose ;
- Installer le paquet tree.



### III- MISE EN PLACE DE L'ENVIRONNEMENT DE TRAVAIL


Pour mettre en marche nos outils :
1) Modifier l'adresse IP définit dans nos fichiers de configuration et remplacer par l'IP de votre server.

2) Démarrage de n8n, Ollama
```powershell
# Passer en mode superutilisateur
- sudo -s
# Si nous voulons activer le TLS, il faudra mettre à true le mot clé (use_tls": false) dans le fichier config.json. Une fois que s'est fait, nous allons rajouter les deux lignes suivantes en dessous du mot clé 
"cert_path": "nom_application.crt",
"key_path": "nom_application.key",

# Créer et configurer le dossier data
mkdir -p data
chown -R 1000:1000 ./data
chmod 750 ./data

# Installation et démarrage de n8n et du nécessaire 
- docker compose up -d

# Vérifier que les conteneurs (prometheus, node exporter, blackbox exporter, etc) ont bien démarré
- docker container ls 

# Pour recreer nos conteneurs si vous vous êtes trompés dans l'ordre d'exécution
docker compose up -d --force-recreate nom_containeur

# Modification des droits du fichier .env
chmod 600 ./.env
```
3) Accéder à l'interface graphique de vos outils :
    - Pour la page d'administration de gophish : http://votre_ipv4:3333
    - Pour les pages de simulation de gophish : http://votre_ipv4:8080

  
**NB :** Il faudra exécuter les commandes ci-dessus dans le terminal en étant à la racine du projet. Le username par défaut est *admin* et le password est celui de la variable *GOPHISH_INITIAL_ADMIN_PASSWORD*

### IV- CONFIGURATION DE GOPHISH POUR LA CAMPAGNE

#### IV.1- 

