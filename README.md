# Veille concurrentielle chaque semaine, par IA, avec Claude

**Une IA lit les nouveaux articles de vos concurrents, chaque semaine, à votre place.** Le lundi matin, Claude ouvre un onglet dans votre navigateur, va sur le blog de chacun de vos concurrents, lit ce qui a été publié depuis la semaine dernière, le range dans un tableau, et vous prépare un document avec des idées de contenus. **Rien n'est publié sans vous : l'IA lit, vous décidez.**

C'est le système présenté dans la vidéo YouTube de la chaîne [EMDIGITAL](https://www.youtube.com/@emdigitalfr). Aucune ligne de code : tout se fait dans la partie conversation de Claude.

Ce dépôt contient :

| Dossier | Contenu |
|---|---|
| [`consigne/`](consigne) | La consigne de veille prête à copier : les sites, la période, les rubriques, le format, ce que vous écartez, les erreurs à ne pas refaire |
| [`skill/`](skill) | La même consigne en skill `/veille`, réutilisable chaque semaine, et comment la créer |
| [`tableau/`](tableau) | Le modèle de tableau (CSV) : Date, Concurrent, Titre, Lien, Sujet, Modifié le |
| [`reglages/`](reglages) | Les 4 réglages de la tâche planifiée, et quoi vérifier si elle ne s'est pas lancée |
| [`contexte/`](contexte) | Le modèle de fiche de contexte de votre entreprise, sans laquelle l'IA propose les idées du concurrent |

## Comment ça marche

Chaque semaine, 3 temps :

1. **Lire.** Claude ouvre un onglet Chrome, va sur le blog de chaque concurrent et lit les articles publiés depuis le dernier passage. L'onglet sur lequel il travaille est encadré de couleur : vous voyez ce qu'il fait.
2. **Ranger.** Chaque article lu devient une ligne du tableau : la date de publication, le concurrent, le titre, le lien, le sujet. C'est ce qui lui évite de relire deux fois le même article, et c'est la mémoire de votre veille.
3. **Proposer.** Il dépose un document sur lequel on clique : un onglet par concurrent, une fiche par article (les points clés, et ce que le concurrent demande à son lecteur de faire), un onglet pour les thèmes communs à plusieurs concurrents, et en bas, des idées pour traiter les mêmes sujets sous votre angle à vous.

Vous recevez une notification quand c'est prêt. Vous gardez les idées qui vous parlent, vous jetez les autres.

## Ce qu'il vous faut

- **Un abonnement Claude** : le premier abonnement payant suffit.
- **L'application Claude** sur votre ordinateur : c'est là que l'IA garde votre projet, et qu'elle peut travailler seule chaque semaine.
- **Le navigateur Chrome**, avec l'extension Claude pour Chrome.
- **Un tableur** pour le tableau de veille (Google Sheets, par exemple).
- **Les adresses des blogs** de vos concurrents, et une heure dans la semaine où votre ordinateur est toujours allumé.

## Installation, en 4 étapes

1. **Branchez Claude à votre navigateur.** Ajoutez l'extension Claude à Chrome, puis reliez un dossier de votre ordinateur : c'est là que l'IA déposera ses documents. Deux façons de l'utiliser ensuite : dans le petit panneau de l'extension, ou depuis l'application Claude, en lui disant « ouvre un onglet Chrome ». Prenez l'application.
2. **Écrivez la consigne.** Créez un projet dans Claude et rangez-y la [fiche de contexte](contexte/fiche-entreprise.md) de votre entreprise, vos offres et vos articles déjà publiés. Collez la [consigne de veille](consigne/consigne-veille.md), lancez un premier passage sur les 10 derniers articles, puis corrigez en dialogue jusqu'à ce que le document vous convienne. Demandez alors à Claude d'en faire la skill [`/veille`](skill). On n'automatise pas une veille qu'on n'a pas d'abord réglée à la main.
3. **Rangez dans un tableau.** Importez le [modèle de tableau](tableau/modele-veille.csv) dans votre tableur et indiquez-le dans la consigne : chaque article lu y sera ajouté.
4. **Planifiez chaque semaine.** Dites à Claude : « Crée-moi une tâche planifiée, chaque semaine, le lundi à 9 h, qui lance /veille. » Puis vérifiez les [4 réglages](reglages/tache-planifiee.md). Ordinateur allumé, mode auto, case « Nécessite votre ordinateur » cochée : sans ces trois-là, rien ne se lance.

## Combien ça coûte

- **L'abonnement Claude** : le premier abonnement payant, 20 dollars par mois au moment de la vidéo. Vérifiez le tarif en vigueur sur le site d'Anthropic.
- **Pas de serveur, pas de développement** : la tâche tourne sur votre ordinateur, dans votre navigateur.
- **Votre temps** : le premier réglage de la consigne, en dialogue. Ensuite, la lecture du document chaque lundi.

## RGPD et AI Act : ce que le système prévoit

- **L'IA lit des pages publiques** : les articles que vos concurrents publient sur leur blog, comme vous le feriez.
- **Elle n'écrit que chez vous** : dans votre tableau et dans le document déposé dans votre dossier. Elle ne publie rien.
- **Vous choisissez ses outils** : pour chaque tâche, vous cochez les connecteurs auxquels elle a accès. Les autres restent fermés.
- **Vous réglez ses autorisations** : en manuel, elle demande la permission à chaque action ; en auto, elle demande encore avant une action sensible.
- **À faire de votre côté** : ne mettez dans le projet que ce dont la veille a besoin (votre présentation, vos offres, vos articles), pas de données de clients. Respectez les conditions d'utilisation des sites que vous suivez, et ne republiez jamais leurs contenus : la veille sert à trouver vos sujets, pas à copier les leurs.

> Je ne suis pas avocate. Faites valider votre dispositif par un juriste ou votre DPO si vous avez un doute.

## Limites connues

- **Votre ordinateur doit être allumé** à l'heure prévue : la tâche tourne sur votre machine. Sinon, elle ne se lance pas cette semaine-là.
- **Sans fiche de contexte, les idées ne valent rien** : l'IA ne sait pas ce que vous vendez ni à qui, alors elle propose l'idée du concurrent, à peine reformulée. Rangez la fiche dans le projet avant le premier passage.
- **Le premier résultat est rarement le bon** : des fiches trop longues, des sujets hors de votre marché. C'est pour ça que la consigne a deux rubriques « Ce que j'écarte » et « Les erreurs à ne pas refaire », à compléter au fil des semaines.
- **L'IA peut se tromper** sur une date ou un résumé : le lien de chaque article est dans le tableau, vérifiez avant de citer un concurrent.
- **Une idée reste une proposition.** C'est vous qui décidez de ce que vous en faites.

## Aller plus loin

La même méthode s'applique à d'autres lectures répétitives : les appels d'offres, les avis de vos clients, les nouveautés réglementaires de votre secteur.

Vous voulez savoir ce qu'une IA pourrait lire, ranger ou préparer chaque semaine dans votre entreprise ? Je propose un **diagnostic gratuit de 30 minutes** : [prendre rendez-vous](https://tidycal.com/emelineroblot/30-minute-meeting?utm_source=github&utm_medium=readme&utm_campaign=ia-veille-concurrentielle).

## Licence

[MIT](LICENSE) : vous pouvez utiliser, modifier et redistribuer ces modèles, y compris pour vos clients.
