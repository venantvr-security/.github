# venantvr.security

Boîte à outils offensive et défensive de cybersécurité : scanners de vulnérabilités, reconnaissance réseau, analyse statique de code, Threat Intelligence, GRC/audit, anonymisation et outils IoT.

## Repos

### Analyse statique et sécurité applicative (SAST / DAST)

[![Python.PHP.Sec.Scan](https://img.shields.io/badge/Python.PHP.Sec.Scan-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.PHP.Sec.Scan) <sup>public</sup>
*Python* — Scanner de sécurité PHP par analyse statique : taint tracking, AST tree-sitter, 16 vulns, SARIF/HTML, 89 tests

[![typescript.PHP.Sec.Scan](https://img.shields.io/badge/typescript.PHP.Sec.Scan-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/typescript.PHP.Sec.Scan) <sup>public</sup>
*TypeScript* — Extension VS Code de détection de vulnérabilités PHP : taint tracking, diagnostics temps réel

[![Python.Sqli.Detection](https://img.shields.io/badge/Python.Sqli.Detection-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Sqli.Detection) <sup>privé</sup>
*Python* — Scanner d'injections SQL (DSSS) : tests booléens blind, tampering, détection par diff HTTP

[![Python.QueryStringsFromPhp](https://img.shields.io/badge/Python.QueryStringsFromPhp-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.QueryStringsFromPhp) <sup>privé</sup>
*Python* — Extracteur de query strings depuis du code source PHP pour alimenter des outils de scan

[![Python.Scan.IDOR](https://img.shields.io/badge/Python.Scan.IDOR-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/Python.Scan.IDOR) <sup>privé</sup>
*TypeScript* — Scanner DAST d'autorisation (IDOR) en boîte noire basé sur Playwright/TypeScript : exploration multi-sessions et rejeu croisé.

[![Python.HAR.ZAP](https://img.shields.io/badge/Python.HAR.ZAP-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.HAR.ZAP) <sup>privé</sup>
*Python* — Scanner HAR avec intégration OWASP ZAP : corrélation captures HAR et scan dynamique

[![NodeJS.ZAP.Playwright](https://img.shields.io/badge/NodeJS.ZAP.Playwright-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/NodeJS.ZAP.Playwright) <sup>privé</sup>
*JavaScript* — Orchestration DAST en Node.js : Playwright pilote Chromium derriere un proxy OWASP ZAP (scan passif + actif), packagé en Docker Compose

[![firefox-autohar-extension](https://img.shields.io/badge/firefox--autohar--extension-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/firefox-autohar-extension) <sup>public</sup>
*JavaScript* — Firefox extension for automatic HAR network capture - Bug bounty & security testing tool

### Analyse de trafic et fichiers

[![Python.HAR.Scanner](https://img.shields.io/badge/Python.HAR.Scanner-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.HAR.Scanner) <sup>privé</sup>
*Python* — Analyseur de fichiers HAR pour détecter des patterns de sécurité dans le trafic réseau

[![Python.AccessForbiddenFiles](https://img.shields.io/badge/Python.AccessForbiddenFiles-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.AccessForbiddenFiles) <sup>privé</sup>
*Python* — Scanner de fichiers sensibles exposés : détection .env, .git, backups sur serveurs web

[![Python.Traversal.Vulnerabilities](https://img.shields.io/badge/Python.Traversal.Vulnerabilities-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Traversal.Vulnerabilities) <sup>public</sup>
*Python* — Scanner de vulnérabilités path traversal : tests automatisés de séquences ../ sur endpoints

### Reconnaissance, réseau et IDS

[![Python.Nmap.Batch](https://img.shields.io/badge/Python.Nmap.Batch-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Nmap.Batch) <sup>public</sup>
*Python* — Scans réseau en batch avec dashboard Flask : Nmap, Masscan, Netcat, Hping3, multi-threadé, SSE

[![Python.Dome.SubDomains](https://img.shields.io/badge/Python.Dome.SubDomains-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Dome.SubDomains) <sup>public</sup>
*Python* — Énumération de sous-domaines par bruteforce DNS, résolution récursive et APIs tierces

[![Python.Osint.Blackbird](https://img.shields.io/badge/Python.Osint.Blackbird-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Osint.Blackbird) <sup>public</sup>
*Python* — Recherche de noms d'utilisateur sur 500+ plateformes (Blackbird), requêtes async aiohttp

[![Python.Arping](https://img.shields.io/badge/Python.Arping-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Arping) <sup>public</sup>
*Python* — Scanner réseau ARP : découverte de machines via paquets broadcast Scapy

[![Python.Apache.Logs](https://img.shields.io/badge/Python.Apache.Logs-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Apache.Logs) <sup>privé</sup>
*Python* — Analyseur de logs Apache orienté sécurité : clustering K-Means et DBSCAN pour patterns d'attaque

[![Python.Network.Connections](https://img.shields.io/badge/Python.Network.Connections-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Network.Connections) <sup>public</sup>
*Python* — Monitoring en temps réel des connexions réseau actives sur une machine

[![Rust.Nmap.Network](https://img.shields.io/badge/Rust.Nmap.Network-2C2D72?style=for-the-badge&logo=lua&logoColor=white)](https://github.com/venantvr-security/Rust.Nmap.Network) <sup>public</sup>
*Lua* — Laboratoire académique de test d'évasion IDS - Academic IDS evasion testing lab with Rust Commander, Snort, Suricata & Zeek

[![Nmap.Strategies](https://img.shields.io/badge/Nmap.Strategies-2C2D72?style=for-the-badge&logo=lua&logoColor=white)](https://github.com/venantvr-security/Nmap.Strategies) <sup>privé</sup>
*Lua* — Scripts NSE (Lua) pour tests d'évasion IDS : reconnaissance, fragmentation, timing, decoys, bruteforce, fuzzing, DoS. Documentation Mermaid.

[![Scapy.Strategies](https://img.shields.io/badge/Scapy.Strategies-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Scapy.Strategies) <sup>privé</sup>
*Python* — Scripts Python/Scapy de manipulation de paquets IP pour évasion IDS : fragmentation, flags TCP, timing, tunneling ICMP, canaux cachés. Documentation Mermaid.

### Threat Intelligence (CTI) et veille cyber

[![Python.Cyber.Sources](https://img.shields.io/badge/Python.Cyber.Sources-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Cyber.Sources) <sup>privé</sup>
*Python* — Plateforme de veille cyber (CTI) : collecte multi-sources, enrichissement Gemini/KEV/EPSS/IOC, export STIX 2.1, serveur TAXII et dashboard autonome

[![Python.Threat.Intelligence](https://img.shields.io/badge/Python.Threat.Intelligence-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Threat.Intelligence) <sup>privé</sup>
*Python* — Plateforme de Threat Intelligence (TIP) embedded pour la santé : DDD + Event Sourcing + CQRS + agents IA, pile 100% locale (SQLite/LanceDB/Kuzu/Tantivy), extension Rust

[![Python.OpenCTI.RAG](https://img.shields.io/badge/Python.OpenCTI.RAG-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.OpenCTI.RAG) <sup>privé</sup>
*Python* — Plugin RAG in-process et moteur de corrélation de menaces pour OpenCTI : ingestion STIX (Live Stream), embeddings Chroma, API FastAPI

[![Python.Sources.Qualification](https://img.shields.io/badge/Python.Sources.Qualification-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Sources.Qualification) <sup>privé</sup>
*Python* — POC Streamlit d'évaluation métacritique des sources d'information cyber : fiches structurées via LLM (LangChain + Pydantic), persistance SQLite

[![vuejs.sources.qualification](https://img.shields.io/badge/vuejs.sources.qualification-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.sources.qualification) <sup>privé</sup>
*JavaScript* — Qualification métacritique des sources cyber 100% navigateur (Vue 3 + IndexedDB) : fiches structurées via LLM (Claude/Gemini) et module de calibration

[![vuejs.monitoring.sectoral](https://img.shields.io/badge/vuejs.monitoring.sectoral-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.monitoring.sectoral) <sup>privé</sup>
*JavaScript* — POC de veille sectorielle cyber-santé 100% navigateur (Vue 3 + IndexedDB, Gemini, Worker Cloudflare) : cybermenaces visant le secteur de la santé

[![vuejs.monitoring.regulatory](https://img.shields.io/badge/vuejs.monitoring.regulatory-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.monitoring.regulatory) <sup>privé</sup>
*JavaScript* — POC de veille réglementaire médicale 100% navigateur (Vue 3 + IndexedDB, Gemini, Worker Cloudflare) : médicaments, dispositifs médicaux, données de santé

[![vuejs.monitoring.geopolitics](https://img.shields.io/badge/vuejs.monitoring.geopolitics-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.monitoring.geopolitics) <sup>privé</sup>
*JavaScript* — POC de veille cyber-géopolitique 100% navigateur (Vue 3 + IndexedDB, Gemini, Worker Cloudflare) : menaces étatiques, APT, opérations d'influence

### SIEM, Purple Team et orchestration (secureCodeBox)

[![Python.Docker.Wazuh](https://img.shields.io/badge/Python.Docker.Wazuh-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Docker.Wazuh) <sup>privé</sup>
*Python* — POC SIEM applicatif Concilio sur Wazuh 4.10 — ETL canonique en Python, decoders/rules custom, stack Docker single-node, cycle RAZ + réingestion from-scratch outillé.

[![Wazuh.Purple.Team](https://img.shields.io/badge/Wazuh.Purple.Team-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Wazuh.Purple.Team) <sup>privé</sup>
*Python* — Cockpit de formation Purple Team pour Wazuh : statut de VM, scénarios d'attaque MITRE ATT&CK et vérification de détection.

[![secureCodeBox](https://img.shields.io/badge/secureCodeBox-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://github.com/venantvr-security/secureCodeBox) <sup>privé</sup>
*Shell* — Kit de démarrage secureCodeBox avec Kind, WPScan et hook WPVuln Enricher. Installation automatisée avec configuration réseau interactive.

[![vuejs.secureCodeBox.Dashboard](https://img.shields.io/badge/vuejs.secureCodeBox.Dashboard-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://github.com/venantvr-security/vuejs.secureCodeBox.Dashboard) <sup>public</sup>
*Vue* — Interface Vue.js pour piloter secureCodeBox : visualiser les pods, métriques, scans et logs en temps réel

[![python-wpscan-wpvuln-enricher](https://img.shields.io/badge/python--wpscan--wpvuln--enricher-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/python-wpscan-wpvuln-enricher) <sup>public</sup>
*Python* — Hook secureCodeBox pour enrichir les résultats WPScan avec les vulnérabilités connues via l'API WPVulnerability. Image Docker sécurisée (Chainguard, 0 CVE).

[![go-wpscan-wpvuln-enricher](https://img.shields.io/badge/go--wpscan--wpvuln--enricher-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/venantvr-security/go-wpscan-wpvuln-enricher) <sup>public</sup>
*Go* — Hook secureCodeBox pour enrichir les résultats WPScan avec les vulnérabilités connues via l'API WPVulnerability. Zéro dépendances externes, image Docker minimale (Chainguard, 0 CVE).

### Threat Modeling, architecture et DevSecOps

[![vscode.threagile.integration](https://img.shields.io/badge/vscode.threagile.integration-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/vscode.threagile.integration) <sup>privé</sup>
*Python* — Référentiel témoin de Threat Modeling as Code (TMaC) intégré en CI/CD et orienté conformité (RGPD, HDS, OWASP, PCI DSS, AI Act).

[![vscode.threagile.sample](https://img.shields.io/badge/vscode.threagile.sample-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/vscode.threagile.sample) <sup>privé</sup>
*Python* — Application fictive de cabinet médical (CabinetConnect) servant d'exemple d'analyse Threat Modeling as Code pour vscode.threagile.integration.

[![vuejs.github.forge](https://img.shields.io/badge/vuejs.github.forge-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.github.forge) <sup>privé</sup>
*TypeScript* — GitHub Forge : application Vue 3 reconstituant l'architecture d'une organisation GitHub (Bounded Contexts, modèle JSON et diagrammes Mermaid C4).

[![vuejs.secure.design](https://img.shields.io/badge/vuejs.secure.design-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.secure.design) <sup>privé</sup>
*TypeScript* — GitLedger : registre de preuves continu transformant chaque action CI/CD en preuve cryptographique immuable pour audits ISO 27001 / SOC 2.

[![vuejs.k8s.visual](https://img.shields.io/badge/vuejs.k8s.visual-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/vuejs.k8s.visual) <sup>privé</sup>
*HTML* — Simulateur Vue 3 + Vite de mauvaises pratiques Kubernetes (cas FinanceCloud) : bonnes pratiques et rejeu de scénarios d'attaque.

[![Python.Docker.Vault](https://img.shields.io/badge/Python.Docker.Vault-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Docker.Vault) <sup>public</sup>
*Python* — Lab Zero-Trust Vault : mini-vault FastAPI avec authentification Ed25519, anti-rejeu (timestamp + nonce), échange X25519 et ChaCha20-Poly1305.

### GRC, audits et conformité

[![vuejs.regulation.dashboard](https://img.shields.io/badge/vuejs.regulation.dashboard-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/venantvr-security/vuejs.regulation.dashboard) <sup>privé</sup>
*Rust* — Plateforme GRC à référentiel unifié (ISO 27001, RGPD, NIS 2, HDS) : un contrôle satisfait plusieurs normes — Vue 3 local-first, backend Rust/Axum, IA Gemini

[![audit.frameworks](https://img.shields.io/badge/audit.frameworks-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/audit.frameworks) <sup>privé</sup>
*HTML* — Matrice de concordance entre 11 référentiels SSI (ISO 27001/27002, NIST CSF 2.0, DORA, NIS 2, RGPD, HDS v2, PGSSI-S, ReCyF, SecNumCloud, ANSSI).

[![audit.conformite.refs](https://img.shields.io/badge/audit.conformite.refs-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/audit.conformite.refs) <sup>privé</sup>
*HTML* — Poste de travail d'audit de conformité multiréférentiel (ISO 27001, NIS2, RGPD, HDS ; 9 référentiels, 7 secteurs) avec cas Médiatis.

[![audit.risques.ebios](https://img.shields.io/badge/audit.risques.ebios-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/audit.risques.ebios) <sup>privé</sup>
*HTML* — Poste de travail Vue 3 pour conduire et réviser les ateliers EBIOS RM (valeurs métiers, scénarios stratégiques et opérationnels, MITRE ATT&CK).

[![audit.maturite.cmmi](https://img.shields.io/badge/audit.maturite.cmmi-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/audit.maturite.cmmi) <sup>privé</sup>
*HTML* — Application Vue d'audit blanc ISO/IEC 27001 : matrice de traçabilité, cycle PDCA, cotation de maturité CMMI sur preuves et feuille de route SSI.

[![vuejs.mehari.risk](https://img.shields.io/badge/vuejs.mehari.risk-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.mehari.risk) <sup>privé</sup>
*TypeScript* — Plateforme MEHARI d'audit, de gouvernance des risques et de remédiation pour l'application OpenMedic+ (SantéPlus).

[![vuejs.cybervar.fair](https://img.shields.io/badge/vuejs.cybervar.fair-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.cybervar.fair) <sup>privé</sup>
*JavaScript* — arcvar : application Vue 3 + IndexedDB de quantification financière du cyber-risque selon FAIR, pilotée par l'architecture logicielle.

[![vuejs.grc.pas](https://img.shields.io/badge/vuejs.grc.pas-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.grc.pas) <sup>privé</sup>
*TypeScript* — PAS Studio : outil GRC 100 % navigateur (Vue 3 + TypeScript + IndexedDB) pour rédiger un Plan d'Assurance Sécurité (données de santé).

[![vuejs.soc.maturity](https://img.shields.io/badge/vuejs.soc.maturity-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.soc.maturity) <sup>privé</sup>
*TypeScript* — Outil d'auto-évaluation de maturité sécurité et conformité (dérivé du CSET CISA, 54 questions) pour conciergerie médicale B2B.

[![vuejs.audit.simulator](https://img.shields.io/badge/vuejs.audit.simulator-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://github.com/venantvr-security/vuejs.audit.simulator) <sup>privé</sup>
*Shell* — AuditWorkbench Pro : simulateur d'audit de certification HDS v2 et ISO/IEC 27001:2022 selon la méthodologie d'accréditation COFRAC.

[![vuejs.anssi.nice](https://img.shields.io/badge/vuejs.anssi.nice-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.anssi.nice) <sup>privé</sup>
*TypeScript* — CyberSkills Navigator : mise en correspondance des référentiels métiers cyber ANSSI x NICE (NIST SP 800-181), audit de compétences d'équipe, enrichissement IA

[![pia](https://img.shields.io/badge/pia-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/pia) <sup>public</sup>
*TypeScript* — Version web front office de l’application PIA à déployer sur un serveur afin d’en donner l’accès via un navigateur web | Front office of the PIA application to be deployed on a server in order to access it through a web browser.

[![cyber.audit.medical](https://img.shields.io/badge/cyber.audit.medical-6E7681?style=for-the-badge&logo=github&logoColor=white)](https://github.com/venantvr-security/cyber.audit.medical) <sup>privé</sup>
*Documentation* — Dossier de pré-cadrage d'audit cybersécurité et conformité pour une conciergerie médicale privée (matrices de gouvernance et de contrôle).

[![mediatis.dossier.mission](https://img.shields.io/badge/mediatis.dossier.mission-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/mediatis.dossier.mission) <sup>privé</sup>
*HTML* — Dossier de mission d'audit et de conformité pour le cas pédagogique Médiatis (format HTML).

### Gestion de crise, simulateurs et formation

[![cyber.kairos.training](https://img.shields.io/badge/cyber.kairos.training-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/cyber.kairos.training) <sup>privé</sup>
*TypeScript* — Plateforme d'exercices de crise cyber (KAIROS) : moteur déterministe YAML, Arena joueurs, console animateur et personas IA.

[![cyber.kairos.scenarios](https://img.shields.io/badge/cyber.kairos.scenarios-6E7681?style=for-the-badge&logo=github&logoColor=white)](https://github.com/venantvr-security/cyber.kairos.scenarios) <sup>privé</sup>
*Documentation* — Bibliothèque privée de scénarios de crise cyber (YAML) pour la plateforme d'exercices KAIROS (cyber.kairos.training).

[![vuejs.cyber.nexus](https://img.shields.io/badge/vuejs.cyber.nexus-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.cyber.nexus) <sup>privé</sup>
*JavaScript* — CYBER-NEXUS : simulateur Vue 3 de gouvernance de projets cyber, gestion de crise SSI et comitologie.

[![vuejs.cti.nexus](https://img.shields.io/badge/vuejs.cti.nexus-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.cti.nexus) <sup>privé</sup>
*JavaScript* — CTI-NEXUS : simulateur Vue 3 de Cyber Threat Intelligence, matrices opérationnelles et calcul de ROI (cas EnergieFrance Solutions).

[![vuejs.deploy.nexus](https://img.shields.io/badge/vuejs.deploy.nexus-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.deploy.nexus) <sup>privé</sup>
*JavaScript* — DEPLOY-NEXUS : simulateur Vue 3 de déploiement de mesures de sécurité opérationnelle et salle de crise (cas SantéPlus / OpenMedic).

[![vuejs.libs.nexus](https://img.shields.io/badge/vuejs.libs.nexus-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/vuejs.libs.nexus) <sup>public</sup>
*JavaScript* — Bibliothèque Vue.js partagée de l'écosystème NEXUS (CYBER-NEXUS, CTI-NEXUS, DEPLOY-NEXUS).

[![vuejs.cti.frameworks](https://img.shields.io/badge/vuejs.cti.frameworks-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/venantvr-security/vuejs.cti.frameworks) <sup>privé</sup>
*TypeScript* — Simulateur CTI visuel intégré : analyse d'attaques via Cyber Kill Chain, Modèle du Diamant et MITRE ATT&CK.

[![Studi](https://img.shields.io/badge/Studi-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/Studi) <sup>privé</sup>
*HTML* — Documentation pédagogique de la formation « Expert en cybersécurité » (Studi / Hetic) — synthèses, POC/MVP, et chaîne MD→PDF avec rendu Mermaid.

[![Python.Studi.Rag](https://img.shields.io/badge/Python.Studi.Rag-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Studi.Rag) <sup>privé</sup>
*Python* — Tuteur de révision RAG sur cours PDF (interface web + voix) avec indexation par sujet et réponses sourcées.

### Protection des données (RGPD) et IAM

[![Python.RGPD.Crypto](https://img.shields.io/badge/Python.RGPD.Crypto-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.RGPD.Crypto) <sup>privé</sup>
*Python* — Prototype pédagogique de crypto-shredding (RGPD art. 17) : une clé par compte détruite à l'effacement sans réécrire l'historique.

[![Python.RGPD.Patterns](https://img.shields.io/badge/Python.RGPD.Patterns-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.RGPD.Patterns) <sup>privé</sup>
*Python* — Patterns d'architecture RGPD en Python pour rendre une donnée personnelle introuvable et vérifier son effacement effectif.

[![iam.temoin.rbac.abac](https://img.shields.io/badge/iam.temoin.rbac.abac-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/iam.temoin.rbac.abac) <sup>privé</sup>
*JavaScript* — Application témoin IAM (RBAC + ABAC) sur dossiers patients, illustrant les exigences RGPD, ISO 27001:2022, ANSSI et OWASP.

### Recherche et démonstrations de sécurité

[![Python.Ransomware](https://img.shields.io/badge/Python.Ransomware-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Ransomware) <sup>public</sup>
*Python* — Recherche et analyse de mécanismes de ransomware (contexte éducatif et défensif)

[![Python.Session.Hijacking](https://img.shields.io/badge/Python.Session.Hijacking-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Session.Hijacking) <sup>public</sup>
*Python* — Démonstration de détournement de session HTTP : interception, rejeu de cookies, contre-mesures

[![Python.CSRF.Demo](https://img.shields.io/badge/Python.CSRF.Demo-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/venantvr-security/Python.CSRF.Demo) <sup>privé</sup>
*HTML* — Démonstration de vulnérabilités CSRF : formulaires malveillants, tokens anti-CSRF

[![Python.CORS.Handler](https://img.shields.io/badge/Python.CORS.Handler-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.CORS.Handler) <sup>privé</sup>
*Python* — Lab de test de configurations CORS : serveur Flask configurable, vérification cross-origin

[![Python.Network.Pivot](https://img.shields.io/badge/Python.Network.Pivot-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Network.Pivot) <sup>privé</sup>
*Python* — Lab de pivot réseau conteneurisé Docker : 3 machines (attacker + 2 victims), backdoor, Twisted

[![Python.Usb.Test](https://img.shields.io/badge/Python.Usb.Test-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Usb.Test) <sup>privé</sup>
*Python* — Outils de test de sécurité USB : détection de périphériques, analyse de comportement

### Anonymisation, TOR et I2P

[![Rust.Tor.Gatekeeper](https://img.shields.io/badge/Rust.Tor.Gatekeeper-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/venantvr-security/Rust.Tor.Gatekeeper) <sup>privé</sup>
*Rust* — Tor Gatekeeper v2.0 Silver Bullet - Protection réseau transparente forçant tout le trafic via Tor. Stack: Rust/Axum + Vue.js 3. Features: kill switch, MAC/hostname/timezone spoofing, WebRTC/DoH blocking, Tor Guardian.

[![tor.i2p.vpn](https://img.shields.io/badge/tor.i2p.vpn-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/venantvr-security/tor.i2p.vpn) <sup>public</sup>
*Rust* — Passerelle locale SOCKS5/HTTP en Rust routant .onion vers Tor, .i2p vers I2P et le reste en direct, avec interface web de règles et suivi.

[![Tor.Web.Capture](https://img.shields.io/badge/Tor.Web.Capture-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/venantvr-security/Tor.Web.Capture) <sup>public</sup>
*Rust* — Web capture tool with embedded TOR (Arti) for anonymous screenshots and HTML archival via Chrome headless

[![tor-secure-messenger](https://img.shields.io/badge/tor--secure--messenger-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/tor-secure-messenger) <sup>privé</sup>
*Python* — Prototype pédagogique de messagerie sécurisée sur Tor (v3 : pacte conjoint, chiffrement hybride post-quantique, mix-network).

[![Python.Tor.Proxy](https://img.shields.io/badge/Python.Tor.Proxy-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.Tor.Proxy) <sup>privé</sup>
*Python* — Proxy TOR avec interface GTK system tray : rotation d'IP via stem, changement de circuit, anonymat

[![Javascript.TOR.Workflow](https://img.shields.io/badge/Javascript.TOR.Workflow-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/venantvr-security/Javascript.TOR.Workflow) <sup>privé</sup>
*JavaScript* — Visualisations interactives des workflows TOR : routing en oignon, clés, HTTPS, blockchain

### Hardware, IoT et télémétrie

[![Raspberry.Hack](https://img.shields.io/badge/Raspberry.Hack-A8B9CC?style=for-the-badge&logo=c&logoColor=black)](https://github.com/venantvr-security/Raspberry.Hack) <sup>privé</sup>
*C* — Outils de test de sécurité embarquée sur Raspberry Pi : persistence, reconnaissance

[![Raspberry.IpBlocker](https://img.shields.io/badge/Raspberry.IpBlocker-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Raspberry.IpBlocker) <sup>public</sup>
*Python* — Blocage automatique d'IP malveillantes sur Raspberry Pi

[![Python.PiZero.WiFi](https://img.shields.io/badge/Python.PiZero.WiFi-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/venantvr-security/Python.PiZero.WiFi) <sup>privé</sup>
*Python* — Boîte à outils WiFi Raspberry Pi Zero : sniffing Scapy/pyshark, déauth, géoloc, dashboard Flask, Telegram

[![Rust.Tor.Adsb](https://img.shields.io/badge/Rust.Tor.Adsb-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/venantvr-security/Rust.Tor.Adsb) <sup>privé</sup>
*Rust* — Hardened ADS-B collector for general aviation (Chartres/LFOR): polls adsb.lol over Tor, stores to SQLite, two privilege-separated scratch binaries

### Utilitaires

[![PHP.WordPress.Cypher](https://img.shields.io/badge/PHP.WordPress.Cypher-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://github.com/venantvr-security/PHP.WordPress.Cypher) <sup>privé</sup>
*PHP* — Utilitaires de chiffrement et hachage pour WordPress

[![Python.PHP.Gibberish](https://img.shields.io/badge/Python.PHP.Gibberish-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://github.com/venantvr-security/Python.PHP.Gibberish) <sup>privé</sup>
*PHP* — Filtre anti-charabia pour parties locales d'e-mails : entraînement Python (entropie de Shannon, Markov) puis inférence PHP en µs — hybride Python/PHP

## Stack

[![Stack](https://skillicons.dev/icons?i=python,rust,ts,js,vue,lua,php,go,flask,docker,linux,raspberrypi,bash,git&theme=dark)](https://skillicons.dev)

- **Python** pour la majorité des outils (scanners, OSINT, CTI, réseau, RAG, analyse)
- **Vue 3 / TypeScript / JavaScript** pour les simulateurs, plateformes GRC et tableaux de bord
- **Rust / Axum** pour les passerelles réseau, collecteurs durcis et dashboards haute performance
- **Lua / NSE** pour les scripts Nmap d'évasion IDS
- **Tree-sitter** pour l'analyse statique de code PHP
- **Scapy** pour la manipulation de paquets réseau bas niveau
- **Docker / Kubernetes (Kind)** pour les labs conteneurisés et l'orchestration secureCodeBox
- **Wazuh / OWASP ZAP / Nmap / Masscan / Threagile** comme moteurs et outils intégrés
