# Protocole de communication local

Cette page décrit les échanges locaux Gizwits/GAgent utilisés par la
bibliothèque. Pour le détail des champs et des points de données, voir [Encodage et décodage d'une trame brute](trames). Les codes des messages sont regroupés dans [Codes `cmd` et `action`](codes-cmd-action).

## Type de protocole

L'application communique directement avec l'appareil sur le réseau local,
sans passer par le cloud pour lire son état ou lui envoyer une commande.
L'appareil doit avoir été configuré au préalable sur le réseau Wi-Fi.

La découverte utilise **UDP en broadcast**. Les échanges avec un appareil
utilisent ensuite une connexion **TCP** : le client se connecte à son adresse
IP, s'authentifie, puis échange des messages avec lui.

## Ports réseau

| Transport | Port    | Utilisation                                     |
| --------- | ------- | ----------------------------------------------- |
| UDP       | `12414` | Port de destination des demandes de découverte. |
| TCP       | `12416` | Port de l'appareil pour la session locale.      |

Le client utilise un port UDP local attribué par le système pour recevoir
les réponses à sa demande de découverte. Les appareils répondent
depuis le port UDP source `2415`\*.

> [!NOTE] Les règles de pare-feu, l'isolation Wi-Fi, les VLAN ou le réseau Docker peuvent empêcher les échanges. Une adresse IP connue permet d'essayer une connexion directe lorsque le broadcast ne fonctionne pas.

> \* D'après les essais menés par Heatzy

## Découverte d'un appareil

1. Le client envoie une demande de découverte UDP (`cmd:0003`) en broadcast sur
   le réseau local, à destination du port `12414`.
2. Les appareils qui répondent envoient un message de découverte (`cmd:0004`).
3. La bibliothèque récupère notamment l'adresse IP, l'identifiant, l'adresse
   MAC et la product key ; elle associe un nom aux product keys qu'elle connaît.

## Établissement de la connexion

Le client ouvre une connexion TCP vers l'adresse IP de l'appareil, sur le
port `12416` par défaut. Il doit ensuite s'authentifier avant de lire l'état
ou d'envoyer des commandes. La fonction `connect()` réalise ces deux étapes
lors de la connexion initiale.

## Authentification locale

Si le client ne dispose pas déjà du passcode de l'appareil, il le demande à
l'appareil connecté (`cmd:0006`), qui le renvoie (`cmd:0007`). Le client l'utilise
ensuite dans une demande d'authentification (`cmd:0008`) ; l'appareil répond par
un message de résultat (`cmd:0009`).

Dans ce fonctionnement observé, le passcode peut être obtenu localement :
un accès au cloud n'est pas nécessaire pour cette étape. Il ne faut donc pas
considérer cette authentification comme une protection suffisante face à une
personne déjà présente sur le réseau local.

## Lecture de l'état

Le client demande l'état avec `cmd:0090`. L'appareil répond avec `cmd:0091` et les
valeurs de ses datapoints. La bibliothèque sélectionne le codec du produit
pour les décoder et les retourner via `getState()`.

## Envoi d'une commande

Le client prépare les datapoints à modifier à l'aide du codec du produit,
puis envoie la commande sur la connexion TCP (`cmd:0093`). Par exemple,
`sendCommand(device, {mode: 'eco'})` demande le passage en mode éco.
La structure binaire de cette commande est détaillée dans la page sur les
[trames](trames).

## Réception des réponses

L'appareil peut répondre à une lecture d'état et envoyer spontanément des
remontées d'état (`cmd:0091`), par exemple après un changement. Le transport
reconnaît également un message de réponse de commande (`cmd:0094`), contenant un
numéro de séquence et un contenu de réponse.

## Accusé de réception et confirmation

Après une commande `0093`, un appareil peut envoyer une réponse `0094`, qui
contient un numéro de séquence, ou une remontée de son état `0091`.

> [!NOTE] Les appareils testés n'envoient pas systématiquement de réponse `0094` après une commande. Pour vérifier qu'une modification a été appliquée, le client peut manuellement lire l'état de l'appareil et le comparer aux valeurs demandées.

## Heartbeat et reconnexion

Après authentification, le client maintient la session active avec un
heartbeat : il envoie `0015` et attend la réponse `0016`. L'intervalle par
défaut de la bibliothèque est de quatre secondes. Sans réponse dans le délai
prévu, elle ferme la connexion et peut tenter de la rétablir.

La reconnexion TCP automatique est activée par défaut. Après une reconnexion,
le client doit de nouveau authentifier la session : l'exemple
`reconnect-monitor.js` le fait en appelant `device.login()` lors de
l'événement `connected`. Une adresse IP qui a changé peut nécessiter une
nouvelle découverte.
