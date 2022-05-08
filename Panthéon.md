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

`TODO`