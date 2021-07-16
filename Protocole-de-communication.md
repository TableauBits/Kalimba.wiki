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

Une fois connecté, l'utilisateur émet un message `ping` toute les 30s pour conserver son WebSocket avec le serveur.

<table>
  <colgroup>
    <col width="16%" />
    <col width="19%" />
    <col width="19%" />
    <col width="46%" />
  </colgroup>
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
    <td>Identifie l'utilisateur auprès du serveur. En cas de succès, l'uid de l'utilisateur est renvoyé dans le statut de la réponse. </td>
  </tr>
  <tr>
    <td>CLIENT-ping</td>
    <td><ul><li>data: string</li></ul></td>
    <td></td>
    <td> Maintient la connexion WebSocket avec le serveur. </td>
  </tr>
</table>

## Informations des utilisateurs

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
`isAuthorized` et `timestamp` sont des propriétés de Matbay-Legacy et ne seront plus supportées dans Matbay-Yatga:Kalimba. Le niveau d'autorisation d'un utilisateur sera maintenant déterminé par ses rôles et l'utilisation d'un timestamp pour gérer le nombre d'édition du profil n'est plus nécessaire.

### Requêtes WS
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
    <td>USER-get</td>
    <td><ul><li>uids: string[]</li></ul></td>
    <td><ul><li>userInfos: User[]</li></ul></td>
    <td><ul>(USER-update)<li>userInfo: User</li></ul></td>
    <td>Récupère les données de tous les utilisteurs dont les uids sont spécifiés</td>
  </tr>
  <tr>
    <td>USER-get-all</td>
    <td></td>
    <td><ul><li>userInfos: User[]</li></ul></td>
    <td><ul>(USER-update)<li>userInfo: User</li></ul></td>
    <td>Récupère les données de tous les utilisateurs</td>
  </tr>
  <tr>
    <td>USER-edit</td>
    <td><ul><li>userData: User</li></ul></td>
    <td><ul><li>response: ResponseStatus</li></ul></td>
    <td></td>
    <td>Modifie les données de l'utilisateur spécifié. En cas d'échec, rien n'est changé, et la raison est dans la réponse.</td>
  </tr>
  <tr>
    <td>USER-create</td>
    <td><ul><li>userData: User</li></ul></td>
    <td><ul><li>response: ResponseStatus</li></ul></td>
    <td></td>
    <td>Crée un nouvel utilisateur à partir des données passées. En cas d'échec, rien n'est changé, et la raison est dans la réponse.</td>
  </tr>
</table>

