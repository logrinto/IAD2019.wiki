
* Dan
* Nina
* Sam
* Samira
* Stefanos
* Patrick
* Chantal
* Joshua
* Desirée
* Sina
* Selina
* Flavia
* Cheyenne
* Dominique
* ~~Dhondup~~


## Fullname
* Dan Büschlen
* Nina Diem
* Sam Diener
* Samira Duddek
* Stefanos Gjotas
* Patrick Hoffmann
* Chantal Hugentobler
* Joshua Kehrer
* Desirée Lanz
* Sina Obitsch
* Dhondup Roder
* Selina Strickler
* Flavia Tschumi
* Cheyenne Wäny
* Dominique Willi



```sh
mkdir dan
mkdir nina
mkdir sam
mkdir samira
mkdir stefanos
mkdir patrick
mkdir chantal
mkdir joshua
mkdir desiree
mkdir sina
mkdir dhondup
mkdir selina
mkdir flavia
mkdir cheyenne
mkdir dominique

touch ./dan/.gitkeep
touch ./nina/.gitkeep
touch ./sam/.gitkeep
touch ./samira/.gitkeep
touch ./stefanos/.gitkeep
touch ./patrick/.gitkeep
touch ./chantal/.gitkeep
touch ./joshua/.gitkeep
touch ./desiree/.gitkeep
touch ./sina/.gitkeep
touch ./dhondup/.gitkeep
touch ./selina/.gitkeep
touch ./flavia/.gitkeep
touch ./cheyenne/.gitkeep
touch ./dominique/.gitkeep

```

## JSON
[Handlebars Templates](http://tryhandlebarsjs.com/)
```
  {{#each this}}
    <li>{{short}}</li>
  {{/each}}
```

```json
[
  {
    "short": "dan",
    "name": "Dan",
    "fullname": "Dan Büschlen"
  },
  {
    "short": "nina",
    "name": "Nina",
    "fullname": "Nina Diem"
  },
  {
    "short": "sam",
    "name": "Sam",
    "fullname": "Sam Diener"
  },
  {
    "short": "samira",
    "name": "Samira",
    "fullname": "Samira Duddek"
  },
  {
    "short": "stefanos",
    "name": "Stefanos",
    "fullname": "Stefanos Gjotas"
  },
  {
    "short": "patrick",
    "name": "Patrick",
    "fullname": "Patrick Hoffmann"
  },
  {
    "short": "chantal",
    "name": "Chantal",
    "fullname": "Chantal Hugentobler"
  },
  {
    "short": "joshua",
    "name": "Joshua",
    "fullname": "Joshua Kehrer"
  },
  {
    "short": "desiree",
    "name": "Desirée",
    "fullname": "Desirée Lanz"
  },
  {
    "short": "sina",
    "name": "Sina",
    "fullname": "Sina Obitsch"
  },
  {
    "short": "dhondup",
    "name": "Dhondup",
    "fullname": "Dhondup Roder"
  },
  {
    "short": "selina",
    "name": "Selina",
    "fullname": "Selina Strickler"
  },
  {
    "short": "flavia",
    "name": "Flavia",
    "fullname": "Flavia Tschumi"
  },
  {
    "short": "cheyenne",
    "name": "Cheyenne",
    "fullname": "Cheyenne Wäny"
  },
  {
    "short": "dominique",
    "name": "Dominique",
    "fullname": "Dominique Willi"
  }
]

```