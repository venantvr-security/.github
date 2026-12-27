# venantvr.security

Boîte à outils open source de cybersécurité : scanners de vulnérabilités, reconnaissance réseau, analyse statique de code, orchestration secureCodeBox, anonymisation et outils IoT.

## Repos

### Analyse statique et sécurité applicative (SAST / DAST)

[![Python.PHP.Sec.Scan](./badges/Python.PHP.Sec.Scan.svg)](https://github.com/venantvr-security/Python.PHP.Sec.Scan) <sup>public</sup>
*Python* — Scanner de sécurité PHP par analyse statique : taint tracking, AST tree-sitter, 16 vulns, SARIF/HTML, 89 tests

[![typescript.PHP.Sec.Scan](./badges/typescript.PHP.Sec.Scan.svg)](https://github.com/venantvr-security/typescript.PHP.Sec.Scan) <sup>public</sup>
*TypeScript* — Extension VS Code de détection de vulnérabilités PHP : taint tracking, diagnostics temps réel

[![firefox-autohar-extension](./badges/firefox-autohar-extension.svg)](https://github.com/venantvr-security/firefox-autohar-extension) <sup>public</sup>
*JavaScript* — Firefox extension for automatic HAR network capture - Bug bounty & security testing tool

### Analyse de trafic et fichiers

[![Python.Traversal.Vulnerabilities](./badges/Python.Traversal.Vulnerabilities.svg)](https://github.com/venantvr-security/Python.Traversal.Vulnerabilities) <sup>public</sup>
*Python* — Scanner de vulnérabilités path traversal : tests automatisés de séquences ../ sur endpoints

### Reconnaissance, réseau et IDS

[![Python.Nmap.Batch](./badges/Python.Nmap.Batch.svg)](https://github.com/venantvr-security/Python.Nmap.Batch) <sup>public</sup>
*Python* — Scans réseau en batch avec dashboard Flask : Nmap, Masscan, Netcat, Hping3, multi-threadé, SSE

[![Python.Dome.SubDomains](./badges/Python.Dome.SubDomains.svg)](https://github.com/venantvr-security/Python.Dome.SubDomains) <sup>public</sup>
*Python* — Énumération de sous-domaines par bruteforce DNS, résolution récursive et APIs tierces

[![Python.Osint.Blackbird](./badges/Python.Osint.Blackbird.svg)](https://github.com/venantvr-security/Python.Osint.Blackbird) <sup>public</sup>
*Python* — Recherche de noms d'utilisateur sur 500+ plateformes (Blackbird), requêtes async aiohttp

[![Python.Arping](./badges/Python.Arping.svg)](https://github.com/venantvr-security/Python.Arping) <sup>public</sup>
*Python* — Scanner réseau ARP : découverte de machines via paquets broadcast Scapy

[![Python.Network.Connections](./badges/Python.Network.Connections.svg)](https://github.com/venantvr-security/Python.Network.Connections) <sup>public</sup>
*Python* — Monitoring en temps réel des connexions réseau actives sur une machine

[![Rust.Nmap.Network](./badges/Rust.Nmap.Network.svg)](https://github.com/venantvr-security/Rust.Nmap.Network) <sup>public</sup>
*Lua* — Laboratoire académique de test d'évasion IDS - Academic IDS evasion testing lab with Rust Commander, Snort, Suricata & Zeek

### Orchestration (secureCodeBox)

[![vuejs.secureCodeBox.Dashboard](./badges/vuejs.secureCodeBox.Dashboard.svg)](https://github.com/venantvr-security/vuejs.secureCodeBox.Dashboard) <sup>public</sup>
*Vue* — Interface Vue.js pour piloter secureCodeBox : visualiser les pods, métriques, scans et logs en temps réel

[![python-wpscan-wpvuln-enricher](./badges/python-wpscan-wpvuln-enricher.svg)](https://github.com/venantvr-security/python-wpscan-wpvuln-enricher) <sup>public</sup>
*Python* — Hook secureCodeBox pour enrichir les résultats WPScan avec les vulnérabilités connues via l'API WPVulnerability. Image Docker sécurisée (Chainguard, 0 CVE).

[![go-wpscan-wpvuln-enricher](./badges/go-wpscan-wpvuln-enricher.svg)](https://github.com/venantvr-security/go-wpscan-wpvuln-enricher) <sup>public</sup>
*Go* — Hook secureCodeBox pour enrichir les résultats WPScan avec les vulnérabilités connues via l'API WPVulnerability. Zéro dépendances externes, image Docker minimale (Chainguard, 0 CVE).

### Threat Modeling, architecture et DevSecOps

[![Python.Docker.Vault](./badges/Python.Docker.Vault.svg)](https://github.com/venantvr-security/Python.Docker.Vault) <sup>public</sup>
*Python* — Lab Zero-Trust Vault : mini-vault FastAPI avec authentification Ed25519, anti-rejeu (timestamp + nonce), échange X25519 et ChaCha20-Poly1305.

### Conformité et vie privée

[![pia](./badges/pia.svg)](https://github.com/venantvr-security/pia) <sup>public</sup>
*TypeScript* — Version web front office de l’application PIA à déployer sur un serveur afin d’en donner l’accès via un navigateur web | Front office of the PIA application to be deployed on a server in order to access it through a web browser.

### Bibliothèques partagées

[![vuejs.libs.nexus](./badges/vuejs.libs.nexus.svg)](https://github.com/venantvr-security/vuejs.libs.nexus) <sup>public</sup>
*JavaScript* — Bibliothèque Vue.js partagée de l'écosystème NEXUS.

### Recherche et démonstrations de sécurité

[![Python.Ransomware](./badges/Python.Ransomware.svg)](https://github.com/venantvr-security/Python.Ransomware) <sup>public</sup>
*Python* — Recherche et analyse de mécanismes de ransomware (contexte éducatif et défensif)

[![Python.Session.Hijacking](./badges/Python.Session.Hijacking.svg)](https://github.com/venantvr-security/Python.Session.Hijacking) <sup>public</sup>
*Python* — Démonstration de détournement de session HTTP : interception, rejeu de cookies, contre-mesures

### Anonymisation, TOR et I2P

[![tor.i2p.vpn](./badges/tor.i2p.vpn.svg)](https://github.com/venantvr-security/tor.i2p.vpn) <sup>public</sup>
*Rust* — Passerelle locale SOCKS5/HTTP en Rust routant .onion vers Tor, .i2p vers I2P et le reste en direct, avec interface web de règles et suivi.

[![Tor.Web.Capture](./badges/Tor.Web.Capture.svg)](https://github.com/venantvr-security/Tor.Web.Capture) <sup>public</sup>
*Rust* — Web capture tool with embedded TOR (Arti) for anonymous screenshots and HTML archival via Chrome headless

### Hardware, IoT et télémétrie

[![Raspberry.IpBlocker](./badges/Raspberry.IpBlocker.svg)](https://github.com/venantvr-security/Raspberry.IpBlocker) <sup>public</sup>
*Python* — Blocage automatique d'IP malveillantes sur Raspberry Pi

## Stack

[![Stack](https://skillicons.dev/icons?i=python,rust,ts,js,vue,go,lua,docker,linux,raspberrypi,bash,git&theme=dark)](https://skillicons.dev)

- **Python** pour la majorité des outils (scanners, OSINT, réseau, analyse)
- **TypeScript / JavaScript / Vue 3** pour les extensions VS Code/Firefox, bibliothèques et dashboards
- **Rust / Axum / Arti** pour les passerelles réseau, captures Tor et laboratoires IDS
- **Go** pour l'enrichisseur `secureCodeBox` minimaliste
- **Tree-sitter** pour l'analyse statique de code PHP
- **Scapy** pour la manipulation de paquets réseau bas niveau
- **Docker / Kubernetes (secureCodeBox)** pour l'orchestration de scans
- **Nmap / Masscan / Snort / Suricata / Zeek** comme outils intégrés
