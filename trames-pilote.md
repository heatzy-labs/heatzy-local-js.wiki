# Décodage d'une trame de Pilote (4<sup>e</sup> gén.)

## Data points du Pilote

Heatzy Pilote utilise les points de données (datapoints) suivants pour communiquer avec le serveur et l'application Heatzy ([voir la doc. du Pilote](https://heatzylabs.github.io/documentation-produits/doc-produits/api-pilote.html)).

Les points de donnees sont decodes par `getState()`

## État décodé : `PiloteState`

| Champ                    | Type                  | Description                                                                              |
| ------------------------ | --------------------- | ---------------------------------------------------------------------------------------- |
| `mode`                   | `string \| undefined` | Mode configuré : `cft`, `eco`, `fro`, `stop`, `cft1` ou `cft2` ; `undefined` si inconnu. |
| `p1_data1` à `p7_data12` | `number`              | Valeurs de programmation, conservées sous forme d'octets numériques.                     |
| `derog_mode`             | `number`              | Mode de dérogation.                                                                      |
| `derog_time`             | `number`              | Durée de dérogation.                                                                     |
| `lock_switch`            | `number`              | État du verrouillage : `0` désactivé, `1` activé.                                        |
| `time_week`              | `number`              | Valeur du jour de la semaine.                                                            |
| `time_hour`              | `number`              | Valeur du champ horaire.                                                                 |
| `timer_switch`           | `number`              | État de la programmation : `0` désactivée, `1` activée.                                  |

## Envoi d'une trame

Pour une commande Pilote C3 construite par la bibliothèque, le début de
trame est le suivant (valeurs en hexadécimal) :

| Champ     | Valeur                           | Description                                            |
| --------- | -------------------------------- | ------------------------------------------------------ |
| `header`  | `00000003`                       | Début de trame.                                        |
| `len`     | `74`                             | 116 octets suivent ce champ.                           |
| `flag`    | `00`                             | Octet de contrôle.                                     |
| `cmd`     | `0093`                           | Envoi d'une commande.                                  |
| `sn`      | Variable, par exemple `00000001` | Numéro de séquence de la commande.                     |
| `action`  | `01`                             | Modification de datapoints.                            |
| `operate` | Variable                         | Masque des datapoints à modifier et valeurs associées. |

### Datapoints commandables

Les positions ci-dessous concernent le masque de **12 octets** du Pilote C3.
Les octets sont numérotés de `0` à `11`, de gauche à droite ; dans chaque
octet, les bits sont numérotés de `0` (poids faible) à `7` (poids fort).
L'index de valeur correspond à l'octet dans les 96 valeurs qui suivent le
masque, également numéroté à partir de `0`.

Les valeurs binaires ci-dessous représentent l'octet de valeur, et non le bit
du masque. Une plage inclut toutes les valeurs intermédiaires.

| Datapoint      | Octet du masque | Bit | Index de valeur | Valeurs acceptées                                                  | Valeur binaire (1 octet) |
| -------------- | --------------: | --: | --------------: | ------------------------------------------------------------------ | ------------------------ |
| `mode`         |              11 |   0 |               0 | `cft`, `eco`, `fro`, `stop`, `cft1`, `cft2` (encodés de `0` à `5`) | `00000000` à `00000101`  |
| `p1_data1`     |              11 |   1 |               1 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data2`     |              11 |   2 |               2 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data3`     |              11 |   3 |               3 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data4`     |              11 |   4 |               4 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data5`     |              11 |   5 |               5 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data6`     |              11 |   6 |               6 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data7`     |              11 |   7 |               7 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data8`     |              10 |   0 |               8 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data9`     |              10 |   1 |               9 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data10`    |              10 |   2 |              10 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data11`    |              10 |   3 |              11 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p1_data12`    |              10 |   4 |              12 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data1`     |              10 |   5 |              13 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data2`     |              10 |   6 |              14 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data3`     |              10 |   7 |              15 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data4`     |               9 |   0 |              16 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data5`     |               9 |   1 |              17 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data6`     |               9 |   2 |              18 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data7`     |               9 |   3 |              19 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data8`     |               9 |   4 |              20 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data9`     |               9 |   5 |              21 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data10`    |               9 |   6 |              22 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data11`    |               9 |   7 |              23 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p2_data12`    |               8 |   0 |              24 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data1`     |               8 |   1 |              25 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data2`     |               8 |   2 |              26 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data3`     |               8 |   3 |              27 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data4`     |               8 |   4 |              28 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data5`     |               8 |   5 |              29 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data6`     |               8 |   6 |              30 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data7`     |               8 |   7 |              31 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data8`     |               7 |   0 |              32 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data9`     |               7 |   1 |              33 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data10`    |               7 |   2 |              34 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data11`    |               7 |   3 |              35 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p3_data12`    |               7 |   4 |              36 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data1`     |               7 |   5 |              37 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data2`     |               7 |   6 |              38 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data3`     |               7 |   7 |              39 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data4`     |               6 |   0 |              40 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data5`     |               6 |   1 |              41 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data6`     |               6 |   2 |              42 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data7`     |               6 |   3 |              43 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data8`     |               6 |   4 |              44 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data9`     |               6 |   5 |              45 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data10`    |               6 |   6 |              46 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data11`    |               6 |   7 |              47 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p4_data12`    |               5 |   0 |              48 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data1`     |               5 |   1 |              49 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data2`     |               5 |   2 |              50 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data3`     |               5 |   3 |              51 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data4`     |               5 |   4 |              52 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data5`     |               5 |   5 |              53 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data6`     |               5 |   6 |              54 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data7`     |               5 |   7 |              55 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data8`     |               4 |   0 |              56 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data9`     |               4 |   1 |              57 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data10`    |               4 |   2 |              58 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data11`    |               4 |   3 |              59 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p5_data12`    |               4 |   4 |              60 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data1`     |               4 |   5 |              61 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data2`     |               4 |   6 |              62 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data3`     |               4 |   7 |              63 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data4`     |               3 |   0 |              64 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data5`     |               3 |   1 |              65 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data6`     |               3 |   2 |              66 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data7`     |               3 |   3 |              67 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data8`     |               3 |   4 |              68 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data9`     |               3 |   5 |              69 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data10`    |               3 |   6 |              70 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data11`    |               3 |   7 |              71 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p6_data12`    |               2 |   0 |              72 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data1`     |               2 |   1 |              73 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data2`     |               2 |   2 |              74 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data3`     |               2 |   3 |              75 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data4`     |               2 |   4 |              76 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data5`     |               2 |   5 |              77 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data6`     |               2 |   6 |              78 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data7`     |               2 |   7 |              79 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data8`     |               1 |   0 |              80 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data9`     |               1 |   1 |              81 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data10`    |               1 |   2 |              82 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data11`    |               1 |   3 |              83 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `p7_data12`    |               1 |   4 |              84 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `derog_mode`   |               1 |   5 |              85 | entier de `0` à `2`                                                | `00000000` à `00000010`  |
| `derog_time`   |               1 |   6 |              86 | entier de `0` à `255`                                              | `00000000` à `11111111`  |
| `lock_switch`  |               1 |   7 |              87 | `false` ou `true` (encodés `0` ou `1`)                             | `00000000` ou `00000001` |
| `time_week`    |               0 |   0 |              88 | entier de `1` à `7`                                                | `00000001` à `00000111`  |
| `time_hour`    |               0 |   1 |              89 | entier de `0` à `47` (tranches de 30 minutes)                      | `00000000` à `00101111`  |
| `timer_switch` |               0 |   3 |              91 | `false` ou `true` (encodés `0` ou `1`)                             | `00000000` ou `00000001` |

### Exemple :

```json
{
  "mode": "eco",
  "lock_switch": 1
}
```

Début de trame, en hexadécimal, avec `sn = 00000001` pour cet exemple :

```text
00000003 | 74 | 00 | 0093 | 00000001 | 01
header   | len|flag| cmd  | sn       | action
```

Masque de `operate` :

```text
00 80 00 00 00 00 00 00 00 00 00 01
   ^^                            ^^
   lock_switch                   mode
```

Le bit 7 de l'octet 1 active `lock_switch` ; le bit 0 de l'octet 11 active
`mode`. Les autres bits restent à `0` : leurs datapoints ne sont pas modifiés.

Valeurs de `operate` : les 96 octets ci-dessous sont affichés par lignes de
16, dans l'ordre des index `0` à `95`.

```text
Index  0–15 : 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Index 16–31 : 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Index 32–47 : 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Index 48–63 : 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Index 64–79 : 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Index 80–95 : 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00
```

- L'index `0` vaut `01` : le mode est `eco`.
- L'index `87` vaut `01` : le verrouillage est activé.
- Les autres octets valent `00`, ils sont ignorés grâce au masque.

## Lecture d'une trame

Pour une trame de publication d’état du Pilote C3, le début de
trame est le suivant (valeurs en hexadécimal) :

| Champ     | Valeur       | Description                                                  |
| --------- | ------------ | ------------------------------------------------------------ |
| `header`  | `00000003`   | Début de trame.                                              |
| `len`     | `64`         | 100 octets suivent ce champ.                                 |
| `flag`    | `00`         | Octet de contrôle.                                           |
| `cmd`     | `0091`       | Publication de l'état de l'appareil.                         |
| `sn`      | Absent       | Aucun numéro de séquence dans cette trame.                   |
| `action`  | `03` ou `04` | `03` : réponse à une lecture ; `04` : publication spontanée. |
| `operate` | Variable     | 96 octets contenant les valeurs d'état, sans masque.         |

Les positions sont les index des octets dans `operate`, en commençant à `0`.
Chaque datapoint occupe un octet.

| Datapoint      | Index dans `operate` |
| -------------- | -------------------- |
| `mode`         | 0                    |
| `p1_data1`     | 1                    |
| `p1_data2`     | 2                    |
| `p1_data3`     | 3                    |
| `p1_data4`     | 4                    |
| `p1_data5`     | 5                    |
| `p1_data6`     | 6                    |
| `p1_data7`     | 7                    |
| `p1_data8`     | 8                    |
| `p1_data9`     | 9                    |
| `p1_data10`    | 10                   |
| `p1_data11`    | 11                   |
| `p1_data12`    | 12                   |
| `p2_data1`     | 13                   |
| `p2_data2`     | 14                   |
| `p2_data3`     | 15                   |
| `p2_data4`     | 16                   |
| `p2_data5`     | 17                   |
| `p2_data6`     | 18                   |
| `p2_data7`     | 19                   |
| `p2_data8`     | 20                   |
| `p2_data9`     | 21                   |
| `p2_data10`    | 22                   |
| `p2_data11`    | 23                   |
| `p2_data12`    | 24                   |
| `p3_data1`     | 25                   |
| `p3_data2`     | 26                   |
| `p3_data3`     | 27                   |
| `p3_data4`     | 28                   |
| `p3_data5`     | 29                   |
| `p3_data6`     | 30                   |
| `p3_data7`     | 31                   |
| `p3_data8`     | 32                   |
| `p3_data9`     | 33                   |
| `p3_data10`    | 34                   |
| `p3_data11`    | 35                   |
| `p3_data12`    | 36                   |
| `p4_data1`     | 37                   |
| `p4_data2`     | 38                   |
| `p4_data3`     | 39                   |
| `p4_data4`     | 40                   |
| `p4_data5`     | 41                   |
| `p4_data6`     | 42                   |
| `p4_data7`     | 43                   |
| `p4_data8`     | 44                   |
| `p4_data9`     | 45                   |
| `p4_data10`    | 46                   |
| `p4_data11`    | 47                   |
| `p4_data12`    | 48                   |
| `p5_data1`     | 49                   |
| `p5_data2`     | 50                   |
| `p5_data3`     | 51                   |
| `p5_data4`     | 52                   |
| `p5_data5`     | 53                   |
| `p5_data6`     | 54                   |
| `p5_data7`     | 55                   |
| `p5_data8`     | 56                   |
| `p5_data9`     | 57                   |
| `p5_data10`    | 58                   |
| `p5_data11`    | 59                   |
| `p5_data12`    | 60                   |
| `p6_data1`     | 61                   |
| `p6_data2`     | 62                   |
| `p6_data3`     | 63                   |
| `p6_data4`     | 64                   |
| `p6_data5`     | 65                   |
| `p6_data6`     | 66                   |
| `p6_data7`     | 67                   |
| `p6_data8`     | 68                   |
| `p6_data9`     | 69                   |
| `p6_data10`    | 70                   |
| `p6_data11`    | 71                   |
| `p6_data12`    | 72                   |
| `p7_data1`     | 73                   |
| `p7_data2`     | 74                   |
| `p7_data3`     | 75                   |
| `p7_data4`     | 76                   |
| `p7_data5`     | 77                   |
| `p7_data6`     | 78                   |
| `p7_data7`     | 79                   |
| `p7_data8`     | 80                   |
| `p7_data9`     | 81                   |
| `p7_data10`    | 82                   |
| `p7_data11`    | 83                   |
| `p7_data12`    | 84                   |
| `derog_mode`   | 85                   |
| `derog_time`   | 86                   |
| `lock_switch`  | 87                   |
| `time_week`    | 88                   |
| `time_hour`    | 89                   |
| `timer_switch` | 91                   |
