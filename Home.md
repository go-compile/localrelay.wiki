# What is Localrelay
Localrelay is a reverse proxy which is designed to run on your edge device (e.g. your laptop, phone etc). Localrelay allows you to setup failovers and SOCKS proxies to route specific connections various ways, providing both utility and redundancy.

### Torify Example
Assume one wants to proxy Bitwarden over the Tor network. Bitwarden's mobile app does not support SOCKS5 proxies, this is where Localrelay comes in.

A relay can be created in Localrelay which points to Bitwarden's API and routes it over TCP using a SOCKS5 proxy (e.g. 127.0.0.1:9050 Orbot). In the Bitwarden app, the user would direct the API to point to localhost, and of course provide the port of the relay.

### Failover For Self-Hosting Example
If you self-host applications behind a firewall, you may want to access such applications whilst away from home. Furthermore, you may want your device to connect directly via the localnetwork when available, and connect via some proxy/relay service or overlay network when away from home.

A highly secure and free way to set this up utilises Tor as a overlay network. Setup a [Tor hidden-service](https://community.torproject.org/onion-services/setup/) on your server, expose your web-server (or other application) to the Tor network. Additionally, you may want to setup [Client Authentication Using Curve25519 Keys](https://community.torproject.org/onion-services/advanced/client-auth/) to secure access.

#### Advantages of a Tor hidden service:
- Retains high network security (good replacement for hosting a VPN)*
- Free for ever
- Zero bandwidth limits
- No need for port forwarding
- Does not expose your IP address
- End-to-end encryption maintaining privacy 

> **Assumes your have setup client authentication*

#### Disadvantages of a Tor hidden service
- High ping
- Slow connectivity
- Higher volatility

#### Hidden Service Alternatives
Instead of using Tor hidden services as your failover, you could use one of the following, listed most advisable to least:

1. [Ngrok](https://ngrok.com/)
2. [Localrelay](https://github.com/go-compile/localrelay/releases) on a public server (e.g. VPS)
3. [Cloudflared](https://github.com/cloudflare/cloudflared)
4. [I2P](https://geti2p.net)
5. Port forwarding but IP whitelisted
6. Iptables, Nginx, Trafix proxy etc
7. [Lokinet](https://lokinet.org/) (highly **unadvised** unless you are a network admin)*
8. Port forwarding (exposed to anyone, **unadvised**)

> **Lokinet (by Oxen labs) is a new anonymity overlay network, however, it lacks the ability to firewall incoming connections to your loki address, thus exposing your whole loopback address to the network.<br><br>It is therefore recommended to contain Lokinet to a container or VM, then enforce firewall rules manually.*