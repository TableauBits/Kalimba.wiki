# Principe

Le type de constitution original: chaque utilisateur vote pour toutes les chansons en lui attribuant une note de 1 à 10, et, une fois ces notes normalisées en utilisant la loi normale, la somme cumulée de tous les votes est effectuée et la chanson gagnante est celle qui a le plus grand score.

# Module de votes

* Une collection "votes" contient des objets ayant l'uid d'un utilisateur.
* Chaque objet contient une map<id de la chanson, note>
* La collection vote contient aussi un objet "summary" pour avoir notamment le nombre de vote sans à avoir à écouter tous les objets

## Interface

```ts
interface GradeVote {
  songId: number; // ID de la chanson à laquelle le vote est attribué
  grade: number;  // Valeur du vote. Doit être contenu entre 1 et 10
}

interface GradeUserData {
  uid: string;                 // UID de l'utilisateur auquel ce document se réfère
  values: Map<number, number>; // Map reliant un ID de chanson à un score allant de 1 à 10
}

interface GradeSummary {
  voteCount: number; // Nombre de votes total de tous les utilisateurs de la sontitution.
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
    <td>CST-GRADE-edit</td>
    <td><ul><li>cstId: string</li><li>voteData: GradeVote</li></ul></td>
    <td><ul><li>result: ResponseStatus</li></ul></td>
    <td></td>
    <td> Modifie le document de vote d'un utilisateur pour contenir les informations demandées. </td>
  </tr>
  <tr>
    <td>CST-GRADE-get-all</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td><ul><li>gradeDataUpdate: GradeUserData</li></ul></td>
    <td> Récupère tous les votes accessibles à l'utilisateur qui les demande, et abonne l'utilisateur à leurs changements. </td>
  </tr>
  <tr>
    <td>CST-GRADE-get-user</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td><ul><li>gradeDataUpdate: GradeUserData</li></ul></td>
    <td> Récupère tous les votes de l'utilisateur qui les demande, et abonne l'utilisateur à leurs changements. </td>
  </tr>
  <tr>
    <td>CST-GRADE-get-summary</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td><ul><li>summary: GradeSummary</li></ul></td>
    <td> Récupère le document résumé, et abonne l'utilisateur à ses changements. </td>
  </tr>
  <tr>
    <td>CST-GRADE-unsubscribe</td>
    <td><ul><li>cstId: string</li></ul></td>
    <td></td>
    <td></td>
    <td> Supprime les mises à jours des votes de la constitution demandée. </td>
  </tr>
</table>