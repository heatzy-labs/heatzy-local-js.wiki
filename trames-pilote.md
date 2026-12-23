# Décodage d'une trame de Pilote (4<sup>e</sup> gén.)

## Data points du Pilote

Heatzy Pilote utilise les points de donnees (data points) suivants pour communiquer avec le serveur et l'application Heatzy ([voir la doc. du Pilote](https://heatzylabs.github.io/documentation-produits/doc-produits/api-pilote.html)).

Les points de donnees sont decodes par `getState()`

## État décodé : `PiloteState`

| Champ | Type | Description |
| --- | --- | --- |
| `mode` | `string \| undefined` | Mode configuré : `cft`, `eco`, `fro`, `stop`, `cft1` ou `cft2` ; `undefined` si inconnu. |
| `p1_data1` à `p7_data12` | `number` | Valeurs de programmation, conservées sous forme d'octets numériques. |
| `derog_mode` | `number` | Mode de dérogation. |
| `derog_time` | `number` | Durée de dérogation. |
| `lock_switch` | `number` | État du verrouillage : `0` désactivé, `1` activé. |
| `time_week` | `number` | Valeur du jour de la semaine. |
| `time_hour` | `number` | Valeur du champ horaire. |
| `time_min` | `number` | Valeur du champ minute. |
| `timer_switch` | `number` | État de la programmation : `0` désactivée, `1` activée. |
