# Codex Academy

Formation pratique et bilingue (français, anglais) pour travailler avec **Codex**, l'agent de code d'OpenAI : leçons illustrées, quiz expliqués, examen final, exercices corrigés, projets guidés, fiches mémo et glossaire. Progression enregistrée dans le navigateur, sans compte.

**Site en ligne : [codex-academy-umber.vercel.app](https://codex-academy-umber.vercel.app)**

[English version](README.en.md)

## À qui s'adresse la formation

Aux développeurs et tech leads qui veulent utiliser Codex au quotidien puis le déployer dans une équipe, sans mauvaise surprise : bons réglages de sécurité, consignes de dépôt, automatisation et revue de code.

## Contenu

8 modules, de l'installation à l'usage d'équipe :

| # | Module |
|---|---|
| 01 | Découvrir Codex : surfaces, modèles, offres |
| 02 | Installer et démarrer : CLI, connexion, commandes slash |
| 03 | Sandbox et approbations |
| 04 | AGENTS.md : les consignes du dépôt |
| 05 | Configurer Codex : config.toml, profils, confiance |
| 06 | MCP et outils externes |
| 07 | Automatiser : codex exec et le SDK |
| 08 | Cloud et revue de code |

Chaque module contient une leçon, un quiz de 6 questions expliquées, des exercices corrigés et une fiche mémo. S'y ajoutent deux projets guidés (équiper une équipe, intégrer Codex à la CI et à la revue), un examen final et un glossaire de 20 termes.

Les faits (commandes, options, clés de configuration, modèles) ont été vérifiés dans la [documentation officielle de Codex](https://learn.chatgpt.com/codex/cli) en décembre 2026. Codex évolue vite : vérifiez la documentation officielle avant une décision qui engage l'équipe ou un budget.

## Lancer le site en local

Prérequis : Node.js 24.

```bash
npm ci
npm run dev        # http://localhost:3650
npm test           # intégrité du contenu et progression
npm run build
```

## Organisation

- `content/` : modules (leçon, quiz, exercices, fiche, en `fr` et `en`), projets et glossaire.
- `src/lib/brand.ts` : tout ce qui dépend du sujet (nom, accroches, couleurs du schéma), pour réutiliser la même base sur une autre formation.
- `tests/` : vérifie que chaque module est complet dans les deux langues, que les liens internes existent et qu'aucun tiret cadratin ne s'est glissé.

Stack : Next.js 16, React 19, TypeScript, Tailwind CSS 4, déployé sur Vercel.

## Avertissement

Formation indépendante, non affiliée à OpenAI. « Codex » et « ChatGPT » sont des marques d'OpenAI.

© 2026 Riadh MNASRI. Licence MIT.
