## Message

```typescript
interface Message<T>
{
  event: string
  data: T
}
```

## User



```typescript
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

