# La skill `/veille`

Une skill, c'est une consigne réutilisable : au lieu de recoller la consigne chaque semaine, vous tapez `/veille` dans une conversation, et la tâche planifiée peut l'appeler aussi.

## La créer

1. Commencez par la [consigne](../consigne/consigne-veille.md), en dialogue, jusqu'à ce que le document vous convienne. Chaque correction que vous faites (« raccourcis les fiches », « n'oublie pas l'appel à l'action ») doit finir dans la consigne, souvent dans « Les erreurs à ne pas refaire ».
2. Dans la même conversation, demandez à Claude : « Fais de cette consigne une skill appelée veille. » Il la met au format des skills et vous dit comment l'appeler.
3. Ou partez du fichier [`veille/SKILL.md`](veille/SKILL.md) : remplacez les `[crochets]`, puis collez-le à Claude en lui demandant d'en faire une skill.

Les skills créées dans la partie conversation de Claude ne sont pas les mêmes que celles de la partie code : créez celle-ci côté conversation, là où l'extension Chrome est accessible.

## La faire évoluer

- Un résultat vous déçoit ? Dites-le à Claude, puis demandez-lui de mettre la skill à jour avec la correction.
- Une fois par trimestre, donnez-lui ce que sont devenus vos propres contenus (le trafic, les demandes reçues) : il pourra ajuster les sujets à surveiller et les idées à proposer.
