# Erreurs

Quand un plugin échoue, trois personnes ont besoin de choses différentes. Le **spectateur** doit savoir que ce n'est pas
la faute de TypeType et s'il vaut la peine de réessayer. L'**administrateur** a besoin du détail. L'**auteur** doit
savoir quel code signaler.

## Ce que signale un plugin {#report}

Une fonction renvoie son résultat ou une erreur avec l'un de cinq codes, et un détail pour l'administrateur :

| Code | Quand |
| --- | --- |
| `not_found` | La vidéo, la chaîne ou la page n'existe pas sur le site. |
| `blocked` | Le site a refusé : connexion obligatoire, région, limite de débit. |
| `unavailable` | Le site est en panne, lent, ou a répondu quelque chose que le plugin ne sait pas lire. |
| `bad_input` | La requête n'a pas de sens pour ce plugin, comme un lien qui n'est pas à lui. |
| `unsupported` | Le plugin n'offre pas cette fonction. |

Tout autre code est traité comme un bug du plugin (`plugin_invalid_output`).

## Ce que reçoivent les applications {#api}

Le serveur en fait une erreur d'API avec un `code` stable, le plugin qui a répondu, et si réessayer peut aider :

```json
{
  "error": "upstream_unavailable",
  "code": "upstream_unavailable",
  "source": "upstream",
  "plugin": {"id": "video.typetype.peertube", "name": "PeerTube", "version": "1.0.0"},
  "retryable": true,
  "requestId": "..."
}
```

| Code de l'API | HTTP | Origine | Réessayable | Ce que lit le spectateur |
| --- | --- | --- | --- | --- |
| `upstream_not_found` | 404 | `not_found` | non | Ce contenu n'existe plus sur le site que lit PeerTube. |
| `upstream_blocked` | 502 | `blocked` | non | Le site que lit PeerTube a refusé la demande. |
| `upstream_unavailable` | 503 | `unavailable` | oui | Le site que lit PeerTube ne répond pas pour l'instant. |
| `plugin_bad_input` | 400 | `bad_input` | non | PeerTube ne comprend pas ce lien ou cette demande. |
| `plugin_unsupported` | 400 | `unsupported` | non | PeerTube ne propose pas cela. |
| `plugin_timeout` | 504 | limite de temps atteinte | oui | PeerTube a mis trop de temps à répondre. Réessaie dans un instant. |
| `plugin_error` | 502 | plantage, limite de mémoire | non | PeerTube a échoué sur cette demande. Le problème vient du plugin, pas de TypeType. |
| `plugin_invalid_output` | 502 | réponse illisible pour le serveur | non | Comme `plugin_error`. |
| `plugin_disabled` | 503 | en pause ou en quarantaine | oui | PeerTube est en pause sur ce serveur après plusieurs échecs. Réessaie plus tard. |

Les applications web, TV et Kodi affichent ces messages avec le nom du plugin. Une erreur réessayable porte aussi
`Retry-After: 5`.

## Ce qui compte contre le plugin {#breaker}

Seuls les échecs dont le plugin est lui-même responsable font bouger son disjoncteur : `plugin_timeout`, `plugin_error`
et `plugin_invalid_output`. Une vidéo absente, un site en panne ou une mauvaise requête ne comptent pas. Après cinq
échecs de ce type d'affilée, le plugin est mis en pause une minute, une pause qui double jusqu'à quinze minutes ; mis en
pause cinq fois en une heure, il passe en quarantaine jusqu'à ce qu'un administrateur le réactive.

## Ce que voit l'administrateur {#admin}

La console d'administration montre, pour chaque plugin, son état, ses appels, ses erreurs et son temps de réponse, et
la dernière erreur avec son code, son origine, son détail et son identifiant de requête. Le même identifiant se trouve
dans le journal du serveur : un signalement de spectateur peut donc être retrouvé.

Les actions d'administration ont leurs propres codes :

| Code | HTTP | Sens |
| --- | --- | --- |
| `plugin_approval_required` | 409 | Renvoyez la même requête avec `"approve"` égal à la politique de la réponse. Listez dans son `denied` les autorisations refusées. |
| `plugin_host_taken` | 409 | Un autre plugin actif possède déjà les liens de `host`. |
| `community_warning_not_acknowledged` | 400 | Activer une source communautaire demande d'accepter l'avertissement. |
| `plugin_not_installed` | 404 | Aucun plugin avec cet id. |
| `plugin_no_previous_version` | 409 | Aucune version précédente vers laquelle revenir. |
| `plugin_change_failed` | 422 | Le plugin ne s'est pas chargé, a échoué à ses tests de manifeste, ou a enfreint une règle ; `error` dit laquelle. |
