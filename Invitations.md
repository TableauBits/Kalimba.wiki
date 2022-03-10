# Principe

Pour garder un contrôle sur les personnes ayant un accès au ressources de Matbay, nous passons par un système d'invitation qui sera le seul moyen de créer un compte sur le site. 

# Module d'invitation

Contient :
* Un id qui sera utilisé pour avoir accès à l'invitation.
* L'utilisateur qui a créé cette invitation.
* La date de création.

## Interface

```ts
interface Invite {
   id: string;
   createBy: string;
   data: string;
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