# Écrire un plugin avec un agent IA

Le modèle de plugin est conçu pour qu'un agent de code puisse en faire, avec vous, un plugin qui fonctionne. Il porte
les règles, le protocole et les vérifications dans un seul guide, `AGENTS.md` : les règles qui ne sont jamais
facultatives, l'organisation du dépôt, le manifeste, chaque fonction et ses types, les codes d'erreur, comment appeler
le site par l'hôte, les vérifications à lancer et comment publier. Les autres fichiers ne font qu'indiquer ce guide à
chaque agent :

| Fichier | Lu par |
| --- | --- |
| `AGENTS.md` | Codex, OpenCode, Cursor, GitHub Copilot et les autres agents qui suivent la convention `AGENTS.md` |
| `CLAUDE.md` | Claude Code, qui y charge `AGENTS.md` |
| `.claude/skills/typetype-plugin/SKILL.md` | Claude Code, comme skill `typetype-plugin` |
| `.gemini/settings.json` | Gemini CLI, à qui il dit de lire `AGENTS.md` |

## Comment travailler avec {#workflow}

1. Lancez la [commande du catalogue de plugins](./index.md#ai-agent), ou créez votre dépôt depuis
   [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template), et ouvrez le dossier avec votre agent.
2. Dites-lui quel site prendre en charge et ce que vous voulez : recherche, vidéos, chaînes, commentaires, tendances.
   Indiquez-lui la documentation publique de l'API du site si elle existe.
3. Laissez-le modifier `src/` et le manifeste, et demandez-lui de lancer chaque vérification du guide. Il doit lancer
   `typetype-plugin test` et un `typetype-plugin run` de chaque fonctionnalité contre le vrai site avant de dire que le
   travail est fini.
4. Lisez vous-même le résultat : les hôtes du manifeste, et ce qu'affiche `typetype-plugin validate`. L'administrateur
   approuve exactement cette liste.

## Ce qui reste votre travail {#your-job}

- **L'autorisation.** N'écrivez un plugin que pour un site dont les conditions vous le permettent, et jamais un plugin
  qui contourne un paywall ou une règle de compte. L'index les refuse.
- **Les hôtes.** Demandez le moins d'hôtes possible pour le service. Un agent peut élargir la liste pour faire
  disparaître une erreur ; refusez-le.
- **Les secrets.** Un plugin n'a aucun secret à lui. Les clés d'API sont des réglages que saisit l'administrateur,
  jamais une valeur dans le code.
- **La relecture.** Vous publiez le plugin sous votre nom. Lisez le code avant de taguer une version.

Le protocole sur lequel travaille l'agent est celui que vérifie le serveur : en cas de doute, il peut afficher la
référence avec `typetype-plugin protocol`.
