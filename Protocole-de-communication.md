# Interfaces globales

```ts
interface Message<T> {
  event: string;
  data: T;
}

interface ResponseStatus {
  success: boolean;
  status: string;
}
```

# Modules de l'application

## Connexion de l'utilisateur
Lors de la la connexion, le client doit communiquer au serveur son identité, par le biais de la connexion WebSocket établie. Pour ce faire, il doit envoyer un message du type ci-dessous. Tout autre message sera ignoré tant que cette information ne sera pas donnée.

<table>
  <tr>
    <th>Event</th>
    <th>Request parameters</th>
    <th>Response</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>CLIENT-authenticate</td>
    <td><ul><li>idToken: string</li></ul></td>
    <td><ul><li>response: ResponseStatus</li></ul></td>
    <td>Identifie l'utilisateur auprès du serveur</td>
  </tr>
</table>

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
<table>
  <tr>
    <th>Event</th>
    <th>Request parameters</th>
    <th>Response</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>USER-get-one</td>
    <td><ul><li>uid: string</li></ul></td>
    <td><ul><li>userInfo: User</li></ul></td>
    <td>Récupère les données d'un utilisateur</td>
  </tr>
  <tr>
    <td>USER-get-many</td>
    <td><ul><li>uids: string[]</li></ul></td>
    <td><ul><li>userInfos: User[]</li></ul></td>
    <td>Récupère les données des utilisateurs demandés</td>
  </tr>
  <tr>
    <td>USER-get-all</td>
    <td></td>
    <td><ul><li>userInfos: User[]</li></ul></td>
    <td>Récupère les données de tous les utilisateurs</td>
  </tr>
  <tr>
    <td>USER-edit</td>
    <td><ul><li>userData: User</li></ul></td>
    <td><ul><li>response: ResponseStatus</li></ul></td>
    <td>Modifie les données de l'utilisateur spécifié. En cas d'échec, rien n'est changé, et la raison est dans la réponse.</td>
  </tr>
</table>

