# Encodage et décodage d'une trame brute

## Contenu d’une trame

| Champs    | Role                                                         | Taille   | Requis ?                 |
| --------- | ------------------------------------------------------------ | -------- | ------------------------ |
| `header`  | Marque le début d'une trame                                  | 4 octets | Oui                      |
| `len`     | Nombre d’octets qui suivent `len` jusqu’à la fin de la trame | Oui      |
| `flag`    | Octet de contrôle                                            | 1 octet  | Oui                      |
| `cmd`     | Identifie le type de message                                 | 2 octets | Oui                      |
| `sn`      | Numéro de séquence                                           | 4 octets | Selon le type de message |
| `action`  | Précise le type de message                                   | 1 octet  | Selon le type de message |
| `operate` | Contenu de l'opération                                       | Variable | Selon l'opération        |

### `cmd` et `action`

`cmd` varie selon le type d'échange ; `action` ajoute une précision sur le type d'opération.

| `cmd`  | `action` | Signification                                      |
| ------ | -------- | -------------------------------------------------- |
| `0090` | `02`     | Le client demande l’état de l’appareil.            |
| `0091` | `03`     | L’appareil répond à une demande de lecture d’état. |
| `0091` | `04`     | L’appareil transmet spontanément son état.         |
| `0093` | `01`     | Le client envoie une commande à l’appareil.        |

### `operate`

Ce champs contient les donnees de l'operation (les points de donnees). Ce champ change selon le type de commande et le modèle de produit. Chaque famille de produit dispose de son propre codec pour encoder et decoder ce champs.

## Construire une trame de commande

Pour construire une trame de commande, on commence par préparer le contenu de la commande (`operate`) ; puis on l'encadre avec la bonne longueur (`len`), le `header`, le `flag` et le `sn`. On termine avec `cmd:0093` et `action:01` pour indiquer le type de message.

### Exemple : commande au Pilote (4<sup>e</sup> gén.)

contenu JSON :

```json
{ "mode": "fro" }
```

| `header` | `len` | `flag` | `cmd` | `sn`     | `action` | `operate`                                    |
| -------- | ----- | ------ | ----- | -------- | -------- | -------------------------------------------- |
| 00000003 | 74    | 00     | 0093  | 00000001 | 01       | 0000000000000000000000**01 02**0000000000... |

- `len` est égal a 74 en hexadécimal, soit 116 octets.
- `operate` contient un masque et des valeurs.
  - Le masque indique quel point de donnee doit être modifié : `000000000000000000000001` (Uniquement `mode`).
  - La valeur `enum` du mode `fro` est `02` ; les 95 octets restants sont vide et leur valeur est de `00`.

## Lire une trame

### Envoi d'une demande d’état

Pour lire l’état d'un appareil, le client doit d'abord envoyer une demande de lecture d’état.

| `header` | `len` | `flag` | `cmd` | `sn`   | `action` | `operate` |
| -------- | ----- | ------ | ----- | ------ | -------- | --------- |
| 00000003 | 04    | 00     | 0090  | (vide) | 02       | (vide)    |

### Réception et décodage de la trame

L'appareil répond ensuite avec son état complet.

| `header` | `len` | `flag` | `cmd` | `sn`   | `action` | `operate`         |
| -------- | ----- | ------ | ----- | ------ | -------- | ----------------- |
| 00000003 | 04    | 00     | 0091  | (vide) | 03       | 01000000555555... |

### Exemple : état du Pilote (4<sup>e</sup> gén.)

| `header` | `len` | `flag` | `cmd` | `sn`   | `action` | `operate`                                                                                                                                                                                                    |
| -------- | ----- | ------ | ----- | ------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 00000003 | 64    | 00     | 0091  | (vide) | 03       | **01**0000005555555555550000000000005555555555550000000000005555555555550000000000005555555555550000000000005555555555550000000000000055555555550000000000000055555555550000000005**00**021c00**00**00000000 |

Il est nécessaire d'utiliser un codec pour decoder le contenu de `operate`. Ci-dessous une liste de quelques points de donnees qui peuvent être décodés.
Pas de masque nécessaire pour la lecture de l’état, tous les data points sont affiches directement dans le champs.

| Datapoint      | Position | Valeur | Interprétation               |
| -------------- | -------: | ------ | ---------------------------- |
| `mode`         |        0 | `01`   | Mode **éco**                 |
| `lock_switch`  |       87 | `00`   | Verrouillage **désactivé**   |
| `timer_switch` |       91 | `00`   | Programmation **désactivée** |
