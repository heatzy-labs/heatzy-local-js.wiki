# Codes `cmd` et `action`

## Découverte UDP

| `cmd`  | `action` | Sens               | Signification                       |
| ------ | -------- | ------------------ | ----------------------------------- |
| `0003` | —        | Client → appareils | Demande de découverte en broadcast. |
| `0004` | —        | Appareil → client  | Réponse à la découverte.            |

## Session TCP

| `cmd`  | `action` | Sens              | Signification                                 |
| ------ | -------- | ----------------- | --------------------------------------------- |
| `0006` | —        | Client → appareil | Demande du passcode local.                    |
| `0007` | —        | Appareil → client | Réponse contenant le passcode.                |
| `0008` | —        | Client → appareil | Demande d'authentification avec le passcode.  |
| `0009` | —        | Appareil → client | Résultat de l'authentification.               |
| `0015` | —        | Client → appareil | Heartbeat : demande de maintien de connexion. |
| `0016` | —        | Appareil → client | Réponse au heartbeat.                         |

## État et commandes P0

| `cmd`  | `action`    | Sens              | Signification                                  |
| ------ | ----------- | ----------------- | ---------------------------------------------- |
| `0090` | `02`        | Client → appareil | Demande de lecture de l'état.                  |
| `0091` | `03`        | Appareil → client | Réponse à une demande de lecture d'état.       |
| `0091` | `04`        | Appareil → client | Remontée spontanée de l'état.                  |
| `0093` | `01`        | Client → appareil | Commande de modification de datapoints.        |
| `0094` | Non décodée | Appareil → client | Réponse de commande reconnue par le transport. |
