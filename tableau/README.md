# Le tableau de veille

Le document se lit, le tableau se souvient. Une ligne par article lu, semaine après semaine : c'est la mémoire de votre veille.

## L'installer

1. Créez un tableur (Google Sheets, Excel en ligne…) et importez [`modele-veille.csv`](modele-veille.csv). Supprimez la ligne d'exemple.
2. Donnez à Claude l'accès à ce tableur : par le connecteur de votre outil, ou en le gardant dans le dossier relié si c'est un fichier.
3. Indiquez son nom ou son lien dans la consigne (rubriques « La période » et « Le tableau »).

## Les colonnes

| Colonne | Contenu | À quoi elle sert |
|---|---|---|
| Date | La date de publication de l'article (AAAA-MM-JJ) | Trier, voir le rythme de publication de chaque concurrent |
| Concurrent | Le nom du concurrent, toujours écrit de la même façon | Filtrer par concurrent |
| Titre | Le titre de l'article | Le retrouver d'un coup d'œil |
| Lien | L'adresse de l'article | Ne jamais relire deux fois le même article |
| Sujet | Le sujet, en quelques mots | Repérer les thèmes sur lesquels un concurrent insiste |
| Modifié le | Vide au départ ; la date à laquelle un article a été mis à jour | Le contrôle des six mois (ci-dessous) |

## Ce qu'il permet ensuite

- **Dans trois mois** : « Sur quels sujets le concurrent B a-t-il le plus publié ce trimestre ? »
- **Dans six mois** : « Reprends les articles du tableau publiés il y a plus de six mois et regarde lesquels ont été modifiés. Note la date dans la colonne Modifié le. » Un concurrent qui met à jour un sujet, c'est peut-être le moment de rafraîchir le vôtre.
- **Une fois par trimestre** : donnez à Claude ce que sont devenus vos propres contenus (le trafic, les demandes) pour qu'il ajuste la consigne.
