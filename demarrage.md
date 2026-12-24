# Bien démarrer avec `@heatzy/local`

`@heatzy/local` permet de découvrir des appareils Heatzy, de lire leur état
et de leur envoyer des commandes sur le réseau local. Les appareils doivent
déjà être connectés au Wi-Fi.

## Installation

> [!NOTE] Le paquet n'est pas encore publié sur npm. Pour utiliser la version alpha, clonez le dépôt, puis installez-le depuis le dossier de votre projet Node.js :

```bash
git clone https://github.com/heatzy-labs/heatzy-local-js.git
cd mon-projet
npm install ../heatzy-local-js
```

## Premier essai

### Découvrir les appareils

Depuis le dossier du dépôt cloné, lancez l'exemple de découverte :

```bash
node example/discovery.js
```

[Voir l'exemple dans le code](https://github.com/heatzy-labs/heatzy-local-js/blob/main/example/discovery.js)

> [!NOTE] Si la découverte UDP ne fonctionne pas sur votre réseau, vous pouvez lire l'état en indiquant directement l'adresse IP de l'appareil.

### Lire l'état d'un appareil

Depuis le dossier du dépôt cloné, remplacez `ip-locale` par celle de votre appareil :

```bash
node example/get-device-state.js ip-locale
```

[Voir l'exemple dans le code](https://github.com/heatzy-labs/heatzy-local-js/blob/main/example/get-device-state.js)

> [!NOTE] Cet exemple utilise le codec Pilote C3 par défaut. Pour un Pilote Pro, la connexion doit préciser sa product key.

## Commandes de l'API

### `discover()`

Recherche les appareils disponibles sur le réseau local. [Voir l'API](api#discoveroptions).

### `connect()`

Ouvre et authentifie une connexion locale à un appareil. [Voir l'API](api#connect).

### `getState()`

Lit et décode l'état actuel d'un appareil connecté. [Voir l'API](api#getstate).

### `sendCommand()`

Envoie une commande à un appareil connecté. [Voir l'API](api#sendcommand).
