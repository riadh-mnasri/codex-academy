## Votre premier tour de piste

Sur un petit projet personnel :

1. Installez le CLI et connectez-vous.
2. Demandez une explication de l'architecture.
3. Demandez un test pour un cas limite, avec la commande de test à lancer.
4. Relisez le diff et committez.

Notez ce que Codex a fait sans vous demander, et ce pour quoi il a demandé une approbation.

<!-- solution -->
Vous devez obtenir un test qui passe et un diff limité au fichier de test. Si Codex a modifié du code de production, votre consigne n'était pas assez précise : ajoutez « ne modifie pas le code de production ». Les demandes d'approbation dépendent de votre politique (module suivant).

## Diagnostiquer une session

Codex semble utiliser un autre modèle que prévu et refuse d'écrire hors du dossier courant. Quelles commandes lancez-vous pour comprendre ?

<!-- solution -->
`/status` pour voir le modèle, la politique d'approbation, le mode sandbox et le dossier de travail. `/model` pour changer de modèle. `/permissions` pour ajuster ce que Codex peut faire. L'écriture hors du dossier dépend du sandbox (module 3) : `--add-dir` ou `writable_roots` pour l'autoriser.
