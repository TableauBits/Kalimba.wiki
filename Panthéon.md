# Principe

Regroupe les chansons gagnantes des constitutions précédentes afin d'éviter des doublons avec de futures constitutions. Contient aussi des informations plus secondaire (utilisateur qui a ajouté la chanson, date, constitution, etc).

# Module du Panthéon

`TODO`

## Interface

``` ts
interface CstInfos {
   season: number;
   part: number;
   name: string;
   // users: string[];
   // type: ConstitutionType;   Peut-être plus tard
}
```

``` ts
interface History {
   cstInfos: CstInfos;
   date: string;
   victorySong: Song;
}
```

## Requêtes WS

`TODO`