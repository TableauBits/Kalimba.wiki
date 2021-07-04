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
|      Event      | Request parameters |     Response     |
| :-------------: | :----------------: | ---------------- |
|  USER-get-user  |    - uid: string   | - userInfo: User |


