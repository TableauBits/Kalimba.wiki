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
    description: string;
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
    <td></td>
    <td><ul>(USER-update)<li>userInfo: User</li></ul></td>
    <td>Récupère les données de tous les utilisteurs dont les uids sont spécifiés</td>
  </tr>
  <tr>
    <td>USER-get-all</td>
    <td></td>
    <td></td>
    <td><ul>(USER-update)<li>userInfo: User</li></ul></td>
    <td>Récupère les données de tous les utilisateurs</td>
  </tr>
  <tr>
    <td>USER-edit</td>
    <td><ul><li>userData: User</li></ul></td>
    <td></td>
    <td></td>
    <td>Modifie les données de l'utilisateur spécifié.</td>
  </tr>
  <tr>
    <td>USER-create</td>
    <td><ul><li>userData: User</li></ul></td>
    <td></td>
    <td></td>
    <td>Crée un nouvel utilisateur à partir des données passées.</td>
  </tr>
  <tr>
    <td>USER-unsubscribe</td>
    <td><ul><li>uids: string[]</li></ul></td>
    <td></td>
    <td></td>
    <td>Stoppe les mises à jours pour les utilisateurs dont les uids sont spécifiés.</td>
  </tr>
</table>

## Informations des constitutions

### Interface
```ts
interface Constitution {
  id: string;
  season: number;
  part: number;
  name: string;
  isPublic: boolean;
  anonymousLevel: number;  // enum AnonymousLevel (0: rien | 1: le nom des utilisateurs | 2: tout sauf le son)
  type: number;            // enum ConstitutionType
  state: number;
  playlistLink: string;

  users: string[];      // user[0] est le président
  maxUserCount: number;
  numberOfSongsPerUser: number;
}
```
Les votes et les chansons seront disponible à partir de collection à part (respectivement `votes` et `songs`), se situant sur le même chemin que la constitution sur Firebase. Contrairement à Matbay-Legacy, on ne stocke plus le gagnant et la chanson gagnante.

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
    <td>CST-get</td>
    <td><ul><li>ids: string[]</li></ul></td>
    <td></td>
    <td><ul>(CST-update)<li>cstInfo: Constitution</li></ul></td>
    <td>Récupère les données de tous les constitutions dont les ids sont spécifiés</td>
  </tr>
  <tr>
    <td>CST-get-from-user</td>
    <td></td>
    <td></td>
    <td><ul>(CST-update)<li>cstInfo: Constitution</li></ul></td>
    <td>Récupère toutes les constitutions auxquelles l'utilisateur utilisateur a accès</td>
  </tr>
  <tr>
    <td>CST-create</td>
    <td><ul><li>cstData: Constitution</li></ul></td>
    <td></td>
    <td><ul>(CST-update)<li>cstInfo: Constitution</li></ul></td>
    <td>Crée une nouvelle constitution à partir des données passées.</td>
  </tr>
  <tr>
    <td>CST-join</td>
    <td><ul><li>id: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Ajoute l'utilisateur à la liste des utilisateurs de la constitution</td>
  </tr>
  <tr>
    <td>CST-state</td>
    <td><ul><li>id: string</li></ul><ul><li>state: number</li></ul></td>
    <td></td>
    <td><ul>(CST-update)<li>cstInfo: Constitution</li></ul></td>
    <td> Modifie l'état de la constitution. Seul le président peut apporter une modification </td>
  </tr>
  <tr>
    <td>CST-NameURL</td>
    <td><ul><li>id: string</li></ul><ul><li>name: string | undefined</li></ul><ul><li>url: string | undefined</li></ul></td>
    <td></td>
    <td><ul>(CST-update)<li>cstInfo: Constitution</li></ul></td>
    <td> Modifie le nom et/ou l'URL de la playlist de la constitution. Seul le président peut apporter une modification </td>
  </tr>
  <tr>
    <td>CST-unsubscribe</td>
    <td><ul><li>ids: string[]</li></ul></td>
    <td></td>
    <td></td>
    <td>Stoppe les mises à jours pour les constitutions dont les ids sont spécifiés.</td>
  </tr>
</table>

## Informations des chansons 

Les chansons sont stockés dans une sous-collection d'une constitution.

### Interface

```ts
interface Song {
    id: number
    title: string;     // shortTitle sur Matbay-Legacy
    platform: number;  // enum SongPlatform
    url: string;
    user: string;      // patron sur Matbay-Legacy
    author: string;
}
```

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
    <td>CST-SONG-add</td>
    <td><ul><li>cstId: string</li><li>songData: Song</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td> Ajoute une chanson dans une constitution. Une réponse donnera si la requête est un succès ou non. </td>
  </tr>
  <tr>
    <td>CST-SONG-remove</td>
    <td><ul><li>cstId: string</li><li>songID: number</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td> Supprime une chanson dans une constitution. L'utilisateur peut seulement supprimer ses propres chansons. Une réponse donnera si la requête est un succès ou non. </td>
  </tr>
  <tr>
    <td>CST-SONG-get-all</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td><ul><li>songInfo: Song</li></ul></td>
    <td> Abonne l'utilisateur aux chansons d'une constitution. Il doit être membre de la constitution. </td>
  </tr>
  <tr>
    <td>CST-SONG-unsubscribe</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours des chansons de la constitution demandée. </td>
  </tr>
</table>

## Modération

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
    <td>MOD-kick</td>
    <td><ul><li>uid: string</li><li>cstId: string</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td>Supprime toutes les informations d'un utilisateur dans une constitution</td>
  </tr>
  <tr>
    <td>MOD-neutralize</td>
    <td><ul><li>uid: string</li><li>cstId: string</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td>Ajoute/Modifie tous les votes d'un utilisateur à 5</td>
  </tr>
  <tr>
    <td>MOD-clone</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td>Clone une constitution en entier</td>
  </tr>
</table>