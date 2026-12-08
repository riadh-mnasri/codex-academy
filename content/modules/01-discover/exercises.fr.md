## Choisir la surface

Pour chaque situation, choisissez la surface la plus adaptée : CLI, extension IDE, cloud ou GitHub.

1. Corriger un test pendant que vous codez dans VS Code.
2. Lancer une migration longue pendant que vous êtes en réunion.
3. Obtenir un avis sur la PR d'un collègue.
4. Explorer un dépôt inconnu depuis un serveur via SSH.

<!-- solution -->
1. **Extension IDE** : vous restez dans l'éditeur avec le fichier ouvert comme contexte.
2. **Cloud** : la tâche tourne dans un environnement distant, vous relisez le résultat plus tard.
3. **GitHub** : `@codex review` sur la PR.
4. **CLI** : seul le terminal est disponible, et le CLI y est chez lui.

## Rédiger une bonne première tâche

Réécrivez la demande « améliore le module de facturation » pour qu'un agent puisse la mener à bien et que vous puissiez vérifier le résultat.

<!-- solution -->
Exemple : « Dans `billing/invoice.ts`, la remise de fidélité est appliquée deux fois quand le panier contient un abonnement. Écris d'abord un test qui reproduit le cas, corrige le calcul, puis lance `npm test -- billing`. Ne modifie pas l'API publique. »

On y trouve le fichier, le symptôme, la méthode (test d'abord), la commande de vérification et une limite.
