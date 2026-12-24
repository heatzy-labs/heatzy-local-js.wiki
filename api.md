# API Node.js

> Document encore en construction

## `discover(options?)`

`discover()` recherche les appareils Gizwits sur le réseau local. Elle retourne un tableau sans
doublons comprenant notamment l'IP, l'identifiant et la product key (`data3`)
de chaque appareil. `product` contient ses informations si la clé est connue,
ou `null` sinon. Si aucun appareil ne répond, le tableau est vide.

```js
discover(options?: DiscoveryOptions): Promise<DiscoveredDevice[]>
```

| `DiscoveryOptions`   | Type       | Description                                      | Valeur par défaut                                                             |
| -------------------- | ---------- | ------------------------------------------------ | ----------------------------------------------------------------------------- |
| `timeout`            | `number`   | Durée de collecte des réponses en millisecondes. | `3000`                                                                        |
| `listenAddress`      | `string`   | Adresse IPv4 locale d'écoute.                    | `0.0.0.0`                                                                     |
| `broadcastAddresses` | `string[]` | Adresses IPv4 de broadcast à interroger.         | `255.255.255.255` et les adresses de broadcast des interfaces réseau locales. |

La fonction retourne une `Promise<DiscoveredDevice[]>` : un tableau sans
doublons comprenant notamment l'IP, l'identifiant et la product key (`data3`)
de chaque appareil. `product` contient ses informations si la clé est connue,
ou `null` sinon. Si aucun appareil ne répond, le tableau est vide.

Chaque élément du tableau est un `DiscoveredDevice` :

| Champ       | Type                      | Description                                                                      |
| ----------- | ------------------------- | -------------------------------------------------------------------------------- |
| `ip`        | `string`                  | Adresse IP locale de l'appareil.                                                 |
| `id`        | `string`                  | Identifiant de l'appareil.                                                       |
| `data1`     | `string`                  | Adresse MAC Wi-Fi en hexadécimal.                                                |
| `data2`     | `string`                  | Version du firmware Wi-Fi.                                                       |
| `data3`     | `string`                  | Product key.                                                                     |
| `apiServer` | `string`                  | Adresse du serveur API communiquée par l'appareil.                               |
| `version`   | `string`                  | Version communiquée par l'appareil ; sa signification précise reste à confirmer. |
| `data4`     | `string`                  | Données supplémentaires reçues, dont la signification reste à préciser.          |
| `product`   | objet JavaScript imbriqué | Contient `key` `name` et `status` ; ou `null` si la product key est inconnue.    |

### Exemple

```js
[
  //Pilote
  {
    ip: "192.168.1.23",
    id: "device-1",
    data1: "11AA22BB33", // Mac
    data3: "46409c7f29d4411c85a3a46e5ee3703e", //product key
    // Autres champs omis
    product: {
      key: "46409c7f29d4411c85a3a46e5ee3703e",
      name: "Pilote_Soc_C3",
      status: "supported",
    },
  },
  //Produit Gizwits inconnu
  {
    ip: "192.168.1.45",
    id: "device-2",
    data1: "44CC55DD66", // Mac
    data3: "unknown-product-key", //product key
    // Autres champs omis
    product: null,
  },
];
```

## `connect()`

Ouvre une connexion locale et authentifie l'appareil à partir de son adresse IP.
Retourne une promesse contenant l'objet `device` connecté.

```ts
connect(ip: string, options?: DeviceOptions): Promise<GizwitsLanDevice>
connect(options: DeviceOptions & {ip: string}): Promise<GizwitsLanDevice>
```

L'adresse `ip` peut être passée séparément (première signature) ou dans
`options` (seconde signature). Elle est obligatoire dans les deux cas.

| `DeviceOption`    | Description                                                                                            | Valeur par défaut           |
| ----------------- | ------------------------------------------------------------------------------------------------------ | --------------------------- |
| `ip`              | Adresse IP locale de l'appareil ; requise dans `options` si elle n'est pas passée en premier argument. | Aucune : adresse requise.   |
| `port`            | Port TCP de l'appareil.                                                                                | `12416`                     |
| `devicePasscode`  | Passcode local, si déjà connu.                                                                         | Demandé à l'appareil.       |
| `autoReconnect`   | Active la reconnexion TCP automatique après une déconnexion.                                           | `true`                      |
| `reconnectDelay`  | Délai avant une tentative de reconnexion, en millisecondes.                                            | `10000`                     |
| `responseTimeout` | Délai d'attente des réponses aux requêtes de l'appareil, en millisecondes.                             | `5000`                      |
| `pingInterval`    | Intervalle entre les heartbeats, en millisecondes.                                                     | `4000`                      |
| `productKey`      | Product key utilisée pour choisir le codec de l'appareil.                                              | Codec Pilote C3 si absente. |

La promesse retourne un objet `GizwitsLanDevice` connecté et authentifié.
Elle est rejetée si la connexion ou l'authentification échoue.

| Membre de l'objet     | Description                                                                      |
| --------------------- | -------------------------------------------------------------------------------- |
| `isConnected()`       | Indique si la connexion TCP est établie.                                         |
| `login()`             | Authentifie la session, notamment après une reconnexion.                         |
| `destroy()`           | Ferme la connexion et désactive la reconnexion automatique.                      |
| `on(event, listener)` | Écoute les événements, notamment `connected`, `disconnected`, `data` et `error`. |

### Exemple

```js
GizwitsLanDevice {
  options: {ip: '192.168.1.23', devicePasscode: /* passcode obtenu */ ...},
  connected: true,
  autoReconnect: true,
  // Socket, temporisateurs et autres propriétés internes omis
}
```

## `getState()`

Demande l'état actuel d'un appareil connecté et le décode avec son codec produit.
Retourne une promesse contenant l'état décodé du Pilote ou du Pilote Pro.

```ts
getState(device: GizwitsLanDevice, options?: GetStateOptions): Promise<PiloteState | PiloteProState>
```

| Option de `GetStateOptions` | Type      | Valeur par défaut |
| --------------------------- | --------- | ----------------- |
| `useAliases`                | `boolean` | `false`           |

[En savoir plus sur les alias](aliases)

## `subscribe()`

Écoute les états publiés spontanément par un appareil connecté et les transmet
décodés à `callback`. Ne lance pas de lecture initiale ; utilisez `getState()`
pour obtenir immédiatement l'état actuel.

```ts
subscribe(device: GizwitsLanDevice, callback: (state) => void, options?: {useAliases?: boolean}): () => void
```

| Option       | Type      | Valeur par défaut |
| ------------ | --------- | ----------------- |
| `useAliases` | `boolean` | `false`           |

La fonction retourne `unsubscribe()` : appelez-la pour arrêter l'écoute sans
fermer la connexion. L'abonnement reste actif après une reconnexion TCP ; la
session doit alors être réauthentifiée avec `device.login()`.

## `sendCommand()`

Envoie une commande à un appareil connecté, en utilisant son codec produit.
Retourne une promesse de booléen : `true` si une réponse est reçue ou si une relecture confirme la commande, `false` sinon.

```ts
sendCommand(device: GizwitsLanDevice, command: PiloteCommand | PiloteProCommand | WritableCommandAliases, options?: SendCommandOptions): Promise<boolean>
```

| Option de `SendCommandOptions` | Type      | Valeur par défaut |
| ------------------------------ | --------- | ----------------- |
| `responseTimeout`              | `number`  | `1000` ms         |
| `useAliases`                   | `boolean` | `false`           |

Avec `useAliases: true`, les commandes acceptent les [alias commandables](aliases).

Sur le Pilote Pro, `time_week` peut être envoyé en commande. L'écriture de
`time_hour` est désactivée tant que son encodage n'est pas clarifié ; sa lecture
reste disponible avec `getState()`.
