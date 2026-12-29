# Quiz TV

Jeu de quiz HTML à caster sur la TV. Jusqu'à 8 joueurs rejoignent depuis leur téléphone en scannant le QR code affiché à l'écran, rien à installer.

## Jouer
Ouvre l'adresse GitHub Pages du dépôt sur l'écran à caster (ou dans le navigateur de la télé), crée une partie, les joueurs scannent le QR code.

Chaque joueur répond à chaque question sur son téléphone. En option, la voix Google française du navigateur peut poser chaque question à voix haute sur l'écran TV (repli sur une autre voix française si Google n'est pas disponible sur l'appareil). Une bonne réponse rapporte de 100 à 1 000 points selon le temps de réponse : plus elle est rapide, plus elle rapporte. Entre les questions, l'écran affiche uniquement la bonne réponse et l'avancée de chaque joueur (temps, points gagnés, score total, case et camemberts).

## Écran v5
Salon et partie tiennent sur un seul écran, sans défilement : question, 4 réponses et plateau pendant la question ; entre les questions, la bonne réponse, l'avancée des 8 joueurs et le bouton Question suivante sont toujours visibles.

## Connexion v4
Connexion renforcée : l'écran hôte écoute en direct (PeerJS/WebRTC, avec nouvelles tentatives automatiques et serveurs STUN/TURN) et sur un relais MQTT public de secours. Si le réseau bloque la connexion directe (erreur « network »), la partie se crée quand même via le relais, et les téléphones basculent dessus automatiquement. Seuls le prénom et les réponses transitent, le temps de la partie, sur un code éphémère à 6 caractères.

## GitHub Pages
Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
L'adresse sera : https://mathieujallois-oss.github.io/Quiz-TV/
