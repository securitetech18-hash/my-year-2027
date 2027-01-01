MY YEAR 2027 — Tableau de bord personnel

FICHIERS
- index.html : structure de la page
- style.css  : design responsive bleu, blanc et vert
- script.js  : interactions, graphiques et sauvegarde locale

OUVRIR EN LOCAL
1. Décompresser le dossier.
2. Ouvrir index.html dans un navigateur (Chrome, Edge ou Firefox).
3. Les modifications sont sauvegardées automatiquement dans le stockage local du navigateur.

MISE EN LIGNE SUR VERCEL
1. Créer un dépôt GitHub et y envoyer les trois fichiers (index.html, style.css, script.js) à la racine.
2. Sur https://vercel.com, choisir Add New > Project.
3. Importer le dépôt GitHub.
4. Framework Preset : Other ; Build Command : laisser vide ; Output Directory : laisser vide (ou . si demandé).
5. Cliquer Deploy.

IMPORTANT — DONNÉES ET MOTS DE PASSE
Ce tableau de bord utilise localStorage : les données restent dans le navigateur et sur l'appareil utilisé. Elles ne sont pas synchronisées entre appareils. Exporter régulièrement une sauvegarde JSON. Ne pas y inscrire de vrais mots de passe : utiliser un gestionnaire de mots de passe fiable ou un cahier conservé en sécurité. Le tableau de bord peut contenir des rappels, mais pas les secrets eux-mêmes.

Pour une synchronisation entre plusieurs appareils, une authentification et une base de données seront nécessaires dans une version ultérieure.
