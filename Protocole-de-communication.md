# Interfaces globales

### Message
```ts
interface Message<T> {
  event: string;
  data: T;
}
```

# Modules de l'application

## Informations utilisateur
### Interface
```ts
interface User {
    uid: string;
    email: string;
    displayName: string;
    photoURL: string;
    roles: string[];
    // isAuthorized: [boolean, boolean];
    // timestamp: firebase.firestore.FieldValue;
}
```
`isAuthorized` et `timestamp` sont des propriétés de Matbay-Legacy et ne seront plus supporté.

### Requêtes WS
<center>
<table>
  <tr>
    <th>Event</th>
    <th>Request parameters</th>
    <th>Response</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>USER-get-user</td>
    <td><ul><li>uid: string</li></ul></td>
    <td><ul><li>userInfo: User</li></ul></td>
    <td>Récupère les données d'un utilisateur</td>
  </tr>
</table>
</center>

