# FOOT QUIZ LIVE

Application web multijoueur autonome, Node.js 18+, sans dépendances npm.

## Démarrage local
1. Installer Node.js 18 ou plus récent sur un ordinateur.
2. Extraire le ZIP, ouvrir un terminal dans le dossier, lancer `npm start`.
3. Ouvrir http://localhost:3000 sur cet ordinateur. Pour les téléphones et l'iPad sur le même Wi-Fi, utiliser http://ADRESSE-IP-DE-L-ORDINATEUR:3000 (autoriser le port 3000 dans le pare-feu si nécessaire). Créer une partie depuis l'adresse réseau pour obtenir un lien partageable.

## Hébergement public
Déployer le dossier sur un hébergeur Node.js acceptant un processus persistant (par exemple Render ou Railway, conditions et tarifs à vérifier). Commande de démarrage : `npm start`. Le port est fourni par la variable PORT. Utiliser une seule instance. HTTPS est recommandé et généralement fourni par l'hébergeur.

## Jeu
L'animateur entre son prénom, crée une partie, partage le code. Les joueurs rejoignent avant le lancement. Le serveur clôt chaque question après 20 secondes par défaut ou dès que tous ont répondu. L'animateur passe à la question suivante après les résultats. Les scores ne dépendent pas de la vitesse. Les réponses correctes ne sont envoyées aux clients qu'après la clôture. Les questions sont tirées sans doublon dans la banque de 30 questions.

## Limites de cette première version
Les parties sont conservées en mémoire du serveur pendant 24 heures au maximum et perdues en cas de redémarrage. Pas de compte, de base de données, de QR code ni de reprise sur un autre appareil. La session est conservée dans l'onglet lors d'un rafraîchissement. Les joueurs quittant une partie restent inscrits jusqu'à la fin. Les questions peuvent revenir d'une partie à l'autre. Synchronisation par interrogation du serveur toutes les 800 ms. La banque peut être enrichie dans questions.json (points, question, quatre choix, index de la bonne réponse de 0 à 3). Ne pas exposer ce fichier publiquement.
