# Principe

Pour garder un contrôle sur les personnes ayant un accès au ressources de Matbay, nous passons par un système d'invitation qui sera le seul moyen de créer un compte sur le site. Pour cela, il faudra posséder un code d'invitation valide.

# Module d'invitation

Une invitation contient :
* Un id qui sera utilisé pour avoir accès à l'invitation.
* L'utilisateur qui a créé cette invitation.
* La date de création.

## Interface

```ts
interface Invite {
   id: string;
   createBy: string;
   date: string;
}

interface Inviter {
   displayName: string;
   photoURL: string;
}

interface NewAccount {
   uid: string;
   email: string;
   displayName: string;
   photoURL: string;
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
    <td>INVITE-new</td>
    <td></td>
    <td></td>
    <td></td>
    <td> Créé une nouvelle invitation. </td>
  </tr>
  <tr>
    <td>INVITE-delete</td>
    <td><ul><li>id: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime l'invitation spécifiée. </td>
  </tr>
  <tr>
    <td>INVITE-get-all</td>
    <td></td>
    <td></td>
    <td></td>
    <td> Récupère la liste des invitations. </td>
  </tr>
  <tr>
    <td>INVITE-update</td>
    <td></td>
    <td></td>
    <td><ul><li>status: "added" | "removed" | "modified"</li> <li>invite: Invite</li></ul></td>
    <td> Met à jours les données du client. </td>
  </tr>
  <tr>
    <td>INVITE-unsubscribe</td>
    <td></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours des invitations. </td>
  </tr>
<table>

## Requêtes HTTP
<table>
  <colgroup>
    <col width="16%" />
    <col width="12%" />
    <col width="12%" />
    <col width="18%" />
    <col width="42%" />
  </colgroup>
  <tr>
    <th>URL</th>
    <th>HTTP verb</th>
    <th>Body</th>
    <th>Response</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/invite/:id</td>
    <td>GET</td>
    <td></td>
    <td><ul><li>isValid: boolean</li><li>inviter: Inviter</li></ul></td>
    <td> Vérifie si l'invitation demandée est valide et si oui renvoie les informations de l'inviteur. </td>
  </tr>
  <tr>
    <td>/invite/:id</td>
    <td>POST</td>
    <td><ul><li>newAccount: NewAccount</li></ul></td>
    <td><ul><li>response: ResponseStatus</li></ul></td>
    <td> Transmet les informations pour la création d'un nouveau compte. Le résultat de la création en renvoyé à l'utilisateur. </td>
  </tr>
</table>