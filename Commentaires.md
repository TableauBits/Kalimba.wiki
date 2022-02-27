# Principe

TODO

# Module de commentaires

TODO

## Interface

```ts
interface UserComments {
   uid: string;
   comments: Map<number, string>;  // Map<id de la chanson, texte du commentaire>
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
<table>