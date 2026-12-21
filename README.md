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

2) Démarrage de Gophish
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

#### IV.1- Groupe d'utilisateurs pour la campagne
La première des choses que nous faisons est de créer le(s) groupe(s) d'utilisateurs pour notre campagne de phishing. Les figures ci-dessous illustrent cette création et le résultat :

<p align="center">
  <img src="./images/Users_group.png" width="45%">
  <img src="./images/Users_group1.png" width="45%">
</p>

#### IV.2- Template d'email
C'est le modèle d'email que nous allons utiliser en fonction de la plateforme où l'utilisateur devra rebseigner des informations. Les figures ci-dessous illustrent cette création et le résultat :

<p align="center">
  <img src="./images/email_template.png" width="45%">
  <img src="./images/email_template1.png" width="45%">
</p>

#### IV.3- Landing page
Il s'agit de la page qui va nous aider à piéger notre utilisateur. Il peut s'agir de la page de login de google, facebook, youtube, ou une autre page peu importe. Les figures ci-dessous illustrent cette création et le résultat :

<p align="center">
  <img src="./images/Landing_pages.png" width="45%">
  <img src="./images/Landing_pages1.png" width="45%">
</p>

En sélectionnant **Capture Submitted Data** on pourra capturer les données saisi dans le formulaire à l'exception du mot de passe, tous les autres champs seront sélectionnés. En sélectionnant **Capture Passwords** on pourra récupérer le mot de passe et ce dernier sera stocké dans la BD Gophish en clair. En définissant une url dans le champ **Redirect to:**, l'utilisateur sera redirigé vers cette page. Comme nous sommes dans le cadre d'une sensibilisation, nous pouvons créer une page d'information qui expliquera à l'utilisateur l'erreur qu'il vient de faire et le sensibilisera sur le phishing et les enjeux (qu'il doit faire attention et ne pas faire n'importe quoi). 

#### IV.4- Sending Profiles
Ici c'est pour créer un profile de messagerie (SMTP). Il faut que l'email de l'expétiteur (le champ **FROM**) soit pertinent par rapport à la campagne de phishing. Nous devons trouver un serveur de messagerie qui accepte que nous envoyons des mails avec des domaines différents (sinon nous pouvons acheter un domaine dans le cadre de la campagne de phishing). Les figures ci-dessous illustrent cette configuration et le résultat :

<p align="center">
  <img src="./images/email_template.png" width="45%">
  <img src="./images/email_template1.png" width="45%">
</p>

#### IV.5- Campaigns
Tout ce qui précède sont des éléments qui permettent de créer une campagne de phishing. Car qui dit campagne dit envoie des mails dont serveur SMTP. Qui dit campagne, dit aussi modèle/template d'emails. Enfin que dit campagne dit aussi pages de leurres (Landing page) et groupes d'utilisateurs à qui ce leurre ou campagne est destiné. La captures suivantes présente le dernier réglage de notre campagne avant de cliquer sur **Envoyer ou Launch**. Si nous spécifions la date à *Launch Date* sans préciser de date à *Send Emails By (Optional)* alors tous les mails seront envoyés au même moment. Mais si nous voulons un découpage dans l'envoi, il va falloir préeciser la seconde date comme cela les messages seront envoyés progressivement à notre groupe d'utilisateurs.  

<p align="center">
  <img src="./images/Campagne_phishing.png" width="45%">
  <img src="./images/Campagne_phishing1.png" width="45%">
</p>

### V- APPERCU DE LA CAMPAGNE ENCOURS 
Après avoir terminé la configuration de l'écosystème autour de la campagne et avoir cliqué sur **ok**, nous pouvons voir l'état d'avancement de notre campagne comme les images suivantes nous le présentes. 
<p align="center">
  <img src="./images/Dashboard_campagne.png" width="45%">
  <img src="./images/Dashboard_campagne1.png" width="45%">
</p>


<mark>**NB : Rassurez-vous d'avoir des autorisations avant d'exécuter une campagne de phishing**</mark>