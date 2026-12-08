# La consigne de veille

À coller dans une conversation de votre projet Claude, une fois l'extension Chrome installée. Remplacez chaque `[crochet]`, puis supprimez les lignes qui ne vous servent pas.

Faites d'abord un passage **à la main**, en dialogue : regardez le document, corrigez (« raccourcis les fiches », « mets-le à mes couleurs »). Quand le résultat vous convient, demandez à Claude d'en faire une skill (voir [`../skill/`](../skill)). On n'automatise pas une veille qu'on n'a pas d'abord réglée à la main.

---

```text
Tu fais la veille concurrentielle de [nom de votre entreprise].
Avant de commencer, relis la fiche de contexte de l'entreprise rangée dans ce projet :
ce que nous vendons, à qui, comment nous parlons.

LES SITES
Ouvre un onglet Chrome et va sur le blog de chacun de ces concurrents :
- [Concurrent A] : [adresse du blog]
- [Concurrent B] : [adresse du blog]
- [Concurrent C] : [adresse du blog]

LA PÉRIODE
- Premier passage : les 10 derniers articles de chaque blog.
- Les passages suivants : seulement les articles publiés depuis le dernier passage.
  Pour le savoir, regarde le tableau de veille [nom ou lien du tableau] :
  un article qui y figure déjà (même lien) n'est pas relu.

PAR ARTICLE
Une fiche courte :
- le titre, la date de publication et le lien ;
- 3 points clés au plus, une phrase chacun ;
- l'appel à l'action : ce que le concurrent demande à son lecteur de faire en arrivant au bout ;
- le sujet, en quelques mots.

LE FORMAT
Un document HTML interactif, déposé dans le dossier relié [nom du dossier] :
- une vue d'ensemble de la semaine ;
- un onglet par concurrent, avec une fiche par article ;
- un onglet « Thèmes communs » : les sujets traités par plusieurs concurrents à la fois ;
- en bas du document, les idées (voir ci-dessous).
Nomme le fichier avec la date du jour : veille-AAAA-MM-JJ.html.

LE TABLEAU
Ajoute une ligne par article lu dans le tableau de veille :
Date, Concurrent, Titre, Lien, Sujet. Laisse la colonne « Modifié le » vide.

LES IDÉES
Propose 3 idées de contenus pour [nom de votre entreprise].
Pour chaque idée : le sujet repéré chez un concurrent, puis l'angle que nous pourrions prendre,
à partir de la fiche de contexte (nos clients, nos exemples, notre façon de parler).
Une idée n'est jamais l'article du concurrent reformulé.
Tu ne publies rien et tu n'écris rien sur nos sites : tu proposes, nous décidons.

CE QUE J'ÉCARTE
- Les sujets hors de notre marché : [ex. tout ce qui concerne ...].
- Les articles qui ne sont pas des articles de blog (offres d'emploi, mentions légales, pages produit).
- [Autre exclusion].

LES ERREURS À NE PAS REFAIRE
- Des fiches longues et bavardes : 3 points clés au plus.
- Des idées qui reprennent celles du concurrent : toujours un autre angle, le nôtre.
- [Erreur repérée lors d'un passage précédent].
```

---

## Pourquoi chaque rubrique

| Rubrique | Ce qu'elle évite |
|---|---|
| Les sites | Une IA qui « cherche des concurrents » au hasard. Vous les nommez. |
| La période | Relire chaque semaine les mêmes articles. Le tableau sert de mémoire. |
| Par article | Des résumés qui racontent tout l'article. Vous voulez l'essentiel et ce que le concurrent cherche à obtenir. |
| Le format | Un long texte qu'on ne lit pas. Une page sur laquelle on clique se parcourt en quelques minutes. |
| Les idées | Copier son concurrent. Sans la fiche de contexte, l'IA ne peut pas proposer un autre angle : elle propose le même. |
| Ce que j'écarte, les erreurs | Les mêmes défauts d'une semaine sur l'autre. Ajoutez une ligne à chaque fois qu'un résultat vous déçoit. |

L'erreur classique, c'est la consigne vague : « fais de la veille » donne une synthèse vague.
