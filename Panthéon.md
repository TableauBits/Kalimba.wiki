# Principe

Regroupe les chansons gagnantes des constitutions précédentes afin d'éviter des doublons avec de futures constitutions. Contient aussi des informations plus secondaire (utilisateur qui a ajouté la chanson, date, constitution, etc).

# Module du Panthéon

`TODO`

## Interface

``` ts
interface History {
   season: number;
   part: number;
   name: string;
   date: string;
   title: string;
   platform: number;  // enum SongPlatform
   url: string;
   user: string;
   author: string;
   users: string[];
   // type: ConstitutionType;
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
    <td>PANTHEON-add</td>
    <td></td>
    <td></td>
    <td><ul><li>pantheon: PantheonSong</li></ul></td>
    <td> Ajoute une chansons gagnante au panthéon. </td>
  </tr>
  <tr>
    <td>PANTHEON-get-all</td>
    <td></td>
    <td></td>
    <td></td>
    <td> Récupère le Panthéon entier. </td>
  </tr>
  <tr>
    <td> PANTHEON-update</td>
    <td></td>
    <td></td>
    <td><ul><li>pantheon: PantheonSong</li></ul></td>
    <td> Met à jours les données du client. </td>
  </tr>
  <tr>
    <td>PANTHEON-unsubscribe</td>
    <td></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours du Panthéon. </td>
  </tr>
<table>