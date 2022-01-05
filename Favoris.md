# Principe

TODO

# Module de votes

TODO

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
    <td>CST-FAV-add</td>
    <td><ul><li>cstId: string</li><li> songId: number </li></ul></td>
    <td></td>
    <td></td>
    <td> Ajoute une chanson aux favoris de l'utilisateur. </td>
  </tr>
  <tr>
    <td>CST-FAV-remove</td>
    <td><ul><li>cstId: string</li><li> songId: number </li></ul></td>
    <td></td>
    <td></td>
    <td> Retire une chanson aux favoris de l'utilisateur. </td>
  </tr>
  <tr>
    <td>CST-FAV-get</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td> <ul><li> userFavUpdate: UserFavorites </li></ul></td>
    <td> Récupère les favoris accessibles. </td>
  </tr>
  <tr>
    <td>CST-FAV-unsubscribe</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours des favoris de la constitution demandée. </td>
  </tr>
</table>