# Alias d'état

Les alias définissent un format commun pour les états des appareils Heatzy.
Un alias est présent lorsque l'appareil fournit les données nécessaires ;
sinon, les datapoints d'origine restent disponibles.

| Alias | Type | Description | Valeurs |
| --- | --- | --- | --- |
| `lock` | `boolean` | Verrouillage de l'appareil. | `true` ou `false` |
| `programSwitch` | `boolean` | Activation de la programmation. | `true` ou `false` |
| `programs` | `number[][]` | Programmation hebdomadaire : un tableau par jour, avec douze valeurs par jour. | 7 tableaux de 12 entiers |
| `derogation` | `string` | Type de dérogation. | `none`, `boost`, `vacation`, `presence` |
| `derogationTime` | `number` | Durée de la dérogation. | Entier ; unité selon le type de dérogation |
| `localTime` | `string` | Heure locale indiquée par l'appareil. | Format `HH:MM`, de `00:00` à `23:59` |
| `dayOfWeek` | `number` | Numéro du jour indiqué par l'appareil. | Entier de `1` à `7` |

Ces alias peuvent être envoyés avec `sendCommand(..., {useAliases: true})` si le
produit prend en charge leur écriture. Pour les appareils dont l'heure est
codée par demi-heures, `localTime` est arrondi à la demi-heure inférieure
à l'écriture (`18:45` devient `18:30`).
