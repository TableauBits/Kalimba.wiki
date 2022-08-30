# Principe

Une autre manière plus secondaire pour l'utilisateur de montrer son affection pour une chanson. Chaque utilisateur dispose de 8 favoris qu'il peut répartir comme il le souhaite, y compris pour ses propres chansons. Les favoris sont ensuite utilisés dans la période de résultat.

# Module de favoris

* Une collection "favoris" contient des objets ayant l'uid d'un utilisateur.
* Chaque objet contient un array avec les ids des chansons favorites.
* Durant la période de votes, l'utilisateur ne peut recevoir que ses propres favoris. Durant la période de résultats, il reçoit les résultats de tous les utilisateurs inscrits à la constitution.

## Interface

```ts
interface UserFavorites {
  uid: string;                 // UID de l'utilisateur auquel ce document se réfère
  favs: number[];              // ID des chansons favorites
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
    <td>CST-SONG-FAV-add</td>
    <td><ul><li>cstId: string</li><li> songId: number </li></ul></td>
    <td></td>
    <td></td>
    <td> Ajoute une chanson aux favoris de l'utilisateur. </td>
  </tr>
  <tr>
    <td>CST-SONG-FAV-remove</td>
    <td><ul><li>cstId: string</li><li> songId: number </li></ul></td>
    <td></td>
    <td></td>
    <td> Retire une chanson aux favoris de l'utilisateur. </td>
  </tr>
  <tr>
    <td>CST-SONG-FAV-get</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td> <ul><li> userFavUpdate: UserFavorites </li></ul></td>
    <td> Récupère les favoris accessibles. </td>
  </tr>
  <tr>
    <td>CST-SONG-FAV-unsubscribe</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours des favoris de la constitution demandée. </td>
  </tr>
</table>