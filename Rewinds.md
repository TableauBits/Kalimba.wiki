# Principe

Une aggrégation de statistiques dans une période donnée (pour l'instant fixé à une année) pour donner à tous les utilisateurs un récapitulatif de ses constributions et ses résultats sur cette période.

# Module des rewinds

* La base de donnée contient la liste des documents rewinds classés par utilisateur et par période.
* Ces documents doivent être uploadés et générés via MARS.
* Pour l'instant nous avons choisi de ne pas restrindre l'accès aux documents d'un utilisateur à l'autre, mais cela pourrait changer.

## Interface

```ts
interface RwdBaseStats {
  // TODO
}

interface RwdTeam {
  // TODO
}

interface RwdMetadata {
  // TODO
}

interface Rewind {
  baseStats: RwdBaseStats,
  teamSongs: RwdTeam,
  teamVotes: RwdTeam,
  metadata: RwdMetadata,
}
```

## Requêtes WS
<table>
  <colgroup>
    <col width="16%" />
    <col width="12%" />
    <col width="12%" />
    <col width="18%" />
    <col width="42%" />
  </colgroup>
  <tr>
    <th>Event</th>
    <th>Request parameters</th>
    <th>Response</th>
    <th>Subscribe Response</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>RWD-get-year</td>
    <td><ul><li>uid: string</li><li>year: number</li></ul></td>
    <td></td>
    <td> <ul><li> rewindUpdate: Rewind </li></ul> </td>
    <td> Récupère le rewind de l'utilisateur demandé, pour l'année demandée </td>
  </tr>
  <tr>
    <td>RWD-unsubscribe</td>
    <td><ul><li>uid: string</li><li>year: number</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours du rewind de l'utilisateur demandé pour l'année demandée. </td>
  </tr>
</table>