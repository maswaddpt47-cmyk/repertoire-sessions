# repertoire-sessions

Page de recherche du répertoire des sessions Claude et Codex.

- `index.html` : la page entière, sans serveur ni dépendance. Elle s'ouvre d'un
  double-clic ou se dépose sur n'importe quel hébergement.
- Données : `REPERTOIRE.md` de MD-LIB, relu à chaque ouverture. Rien n'est copié
  ici ; la mise à jour vient de la règle 32 de MD-LIB (passation).
- Titre écrit `[Titre](adresse)` dans `REPERTOIRE.md` : il ouvre la session. Sinon,
  un bouton copie le titre.
- Recherche mot par mot : une session sort dès qu'un mot correspond, celles qui
  en contiennent le plus passent devant.
- `REPERES` dans `index.html` : mots cités par un projet mais absents du répertoire.
- Le bouton « commits » envoie les mots saisis à l'API publique de GitHub.
- Si les colonnes du tableau de `REPERTOIRE.md` changent, adapter `COLONNES`
  dans `index.html` : la page affiche sinon une erreur explicite.
- Règles communes et AGORA : celles de MD-LIB.
- Chiffres : aucun chiffre prévu au 29/12/2026, la page ne fait que filtrer une liste.
