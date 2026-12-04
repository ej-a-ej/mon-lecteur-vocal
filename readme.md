# Mon traducteur vocal — 7 langues

## Fichiers
- `index.html` : application
- `manifest.json` : installation comme application web
- `sw.js` : cache hors connexion de l'interface

## Publication avec GitHub Pages
1. Crée un dépôt GitHub public nommé `mon-traducteur-vocal`.
2. Téléverse les trois fichiers à la racine du dépôt.
3. Dans Settings > Pages, choisis `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Ouvre l'adresse GitHub Pages fournie en HTTPS sur le smartphone.
5. Dans Chrome Android, menu ⋮ > Ajouter à l'écran d'accueil (ou Installer l'application).

## Limites importantes
- L'interface et les textes enregistrés localement restent accessibles hors connexion après le premier chargement.
- La traduction de cette version utilise le service MyMemory et nécessite Internet. Le service peut imposer des limites, être indisponible ou faire des erreurs.
- Le texte saisi est envoyé au service de traduction lors d'une traduction. Évite d'y envoyer des informations sensibles.
- La lecture vocale utilise les voix fournies par le système/navigateur. La lecture hors ligne dépend des voix installées sur le téléphone.
- Le clavier chinois fourni est un clavier Pinyin simplifié, pas un moteur IME complet. Pour convertir le pinyin en caractères chinois, active le clavier chinois du téléphone.
- Le clavier virtuel est un complément ; tu peux aussi utiliser le clavier système.
- Cette version ne contient pas encore de moteur de traduction hors ligne. Pour cela, il faut intégrer et télécharger des modèles de traduction compatibles, ce qui augmente nettement la taille de l'application.
- Le comportement dépend du navigateur et de la version Android/iOS. Une ROM personnalisée peut modifier la compatibilité.
