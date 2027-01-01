<p align="center">
  <a href="https://abdullah-zulfiqar.vercel.app/"><img src="assets/header-v5.svg" width="100%" alt="Abdullah Zulfiqar, Applied AI and Full-Stack Engineer. I build AI systems that survive real users. I benchmark AI on real hardware. I build web apps people can run their business on." /></a>
</p>

<p align="center">
  <a href="https://abdullah-zulfiqar.vercel.app/portfolio/galahad-inference-benchmark"><img src="assets/benchmark-v5.svg" width="100%" alt="Galahad vs. vLLM on an NVIDIA A40: median revisit latency fell from 3.29 s to 0.91 s, 3.6 times faster, with 19.5% less measured GPU energy" /></a>
</p>

### What I do

- **AI workflow integration:** AI workflows that answer from your documents, handle conversations, and connect to your APIs and CRM.
- **Full-stack product delivery:** booking platforms and internal tools, including the interfaces, APIs, databases, and deployment they need.
- **Security:** Certified Ethical Hacker; I send fixes upstream to the open source security tools I use.

---

### Selected work

| Project | What it is |
| --- | --- |
| [**Galahad vs. vLLM**](https://abdullah-zulfiqar.vercel.app/portfolio/galahad-inference-benchmark) | NVIDIA A40 inference benchmark I designed and ran · [results](https://github.com/i-redspector/galahad-benchmark-results) |
| [**Excedify PLM & APQP**](https://abdullah-zulfiqar.vercel.app/portfolio/enterprise-cad-plm) | Led full-stack development of manufacturing quality workflows, from bills of materials to risk reviews and approvals |
| [**Cool Breeze Cars**](https://abdullah-zulfiqar.vercel.app/portfolio/cool-breeze-cars) | Booking platform for a Seychelles car rental business; the client came back for a later upgrade |
| [**M3ATRON**](https://abdullah-zulfiqar.vercel.app/portfolio/m3atron-ai-system) | Multi-agent AI tutor; I led backend, database and deployment |
| [**AI Receptionist 2.0**](https://abdullah-zulfiqar.vercel.app/portfolio/ai-receptionist-2-0) | Voice and text receptionist that books appointments and syncs them to HubSpot |
| [**Android UVC Camera**](https://abdullah-zulfiqar.vercel.app/portfolio/android-uvc-camera) | Android module that routes system camera requests to an external USB camera |

---

### Side projects

Built from scratch in Go to learn how each one works.

| Project | What it is |
| --- | --- |
| [**tunstack**](https://github.com/i-redspector/tunstack) | TCP/IP stack that runs in user space; `net/http` works on it unchanged |
| [**cellblock**](https://github.com/i-redspector/cellblock) | Small container runtime for Linux, like `docker run` but without a daemon |
| [**neargraph**](https://github.com/i-redspector/neargraph) | Vector database with its own index, log and file format |
| [**piecework**](https://github.com/i-redspector/piecework) | BitTorrent client with magnet links, DHT and uTP |

---

### Open source

Fixes I have sent upstream to the AI and security tools I use. **42 merged · 30 in review · 28 projects**

**Merged**

| Project | Contribution | PR |
| --- | --- | --- |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | OSS Index findings keep a valid CVSS vector, and Harbor findings skip CWE placeholders and keep the real CWE | [#17400](https://github.com/DefectDojo/django-DefectDojo/pull/17400) · [#17403](https://github.com/DefectDojo/django-DefectDojo/pull/17403) |
| [LangBot](https://github.com/langbot-app/LangBot) | Workflow canvas draws data links in 2 ms instead of 318 ms, and routes variable lines in 4 ms instead of 57 ms | [#3635](https://github.com/langbot-app/LangBot/pull/3635) · [#3766](https://github.com/langbot-app/LangBot/pull/3766) |
| [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) | Fixed the CVE-2020-7247 port and the Dameng and Minecraft JavaScript checks, and stopped PII patterns from matching any long number | [#18383](https://github.com/projectdiscovery/nuclei-templates/pull/18383) · [#18532](https://github.com/projectdiscovery/nuclei-templates/pull/18532) · [#18557](https://github.com/projectdiscovery/nuclei-templates/pull/18557) |
| [httpx](https://github.com/projectdiscovery/httpx) | `-unsafe` mode now sends the `-sni` name, respects the network policy and merges cookies into one header; the cloud API key stays off other hosts on redirect | [#2928](https://github.com/projectdiscovery/httpx/pull/2928) · [#2930](https://github.com/projectdiscovery/httpx/pull/2930) · [#2931](https://github.com/projectdiscovery/httpx/pull/2931) · [#3021](https://github.com/projectdiscovery/httpx/pull/3021) |
| [rawhttp](https://github.com/projectdiscovery/rawhttp) | Per-request proxies work, SOCKS5 proxies respect the timeout, the SNI option works through a proxy, credentials are no longer sent to another host on redirect, and the proxy login header is sent correctly | [#594](https://github.com/projectdiscovery/rawhttp/pull/594) · [#596](https://github.com/projectdiscovery/rawhttp/pull/596) · [#597](https://github.com/projectdiscovery/rawhttp/pull/597) · [#598](https://github.com/projectdiscovery/rawhttp/pull/598) · [#595](https://github.com/projectdiscovery/rawhttp/pull/595) |
| [notify](https://github.com/projectdiscovery/notify) | The Gotify token and custom webhook headers no longer follow redirects to another site | [#625](https://github.com/projectdiscovery/notify/pull/625) · [#626](https://github.com/projectdiscovery/notify/pull/626) |
| [subfinder](https://github.com/projectdiscovery/subfinder) | API keys no longer appear in error messages, multi-part keys keep colons in the secret, and source key headers stay off other hosts on redirect, zoned IPv6 hosts included | [#2107](https://github.com/projectdiscovery/subfinder/pull/2107) · [#2113](https://github.com/projectdiscovery/subfinder/pull/2113) · [#2117](https://github.com/projectdiscovery/subfinder/pull/2117) · [#2118](https://github.com/projectdiscovery/subfinder/pull/2118) |
| [uncover](https://github.com/projectdiscovery/uncover) | Search engine API key headers stay off other hosts on redirect, also on a chain that leaves the host or drops to http, and API keys no longer appear in connection and timeout errors | [#855](https://github.com/projectdiscovery/uncover/pull/855) · [#856](https://github.com/projectdiscovery/uncover/pull/856) · [#877](https://github.com/projectdiscovery/uncover/pull/877) |
| [tlsx](https://github.com/projectdiscovery/tlsx) | Callers can cancel a TLS connection, cipher scan or JARM probe with a context, and `-mm` checks the certificate against the `-sni` name; the cloud API key stays off other hosts on redirect | [#1137](https://github.com/projectdiscovery/tlsx/pull/1137) · [#1174](https://github.com/projectdiscovery/tlsx/pull/1174) · [#1200](https://github.com/projectdiscovery/tlsx/pull/1200) |
| [simplehttpserver](https://github.com/projectdiscovery/simplehttpserver) | `-py` directory listings no longer crash under many requests at once | [#245](https://github.com/projectdiscovery/simplehttpserver/pull/245) |
| [asnmap](https://github.com/projectdiscovery/asnmap) | The cloud API key stays off other hosts on redirect, also on a chain that leaves the host and comes back | [#864](https://github.com/projectdiscovery/asnmap/pull/864) · [#878](https://github.com/projectdiscovery/asnmap/pull/878) |
| [interactsh](https://github.com/projectdiscovery/interactsh) | The TLS check response is closed, so its connection is reused | [#1625](https://github.com/projectdiscovery/interactsh/pull/1625) |
| [nuclei](https://github.com/projectdiscovery/nuclei) | Empty environment variables stay empty in templates | [#9075](https://github.com/projectdiscovery/nuclei/pull/9075) |
| [utils](https://github.com/projectdiscovery/utils) | `http://intranet/` style hosts and `HTTPS://` links parse correctly, the cloud API key stays off other hosts on redirect, a single IPv6 address is a /128 instead of a /64, and `IndexAny` and `Truncate` return the right result | [#907](https://github.com/projectdiscovery/utils/pull/907) · [#908](https://github.com/projectdiscovery/utils/pull/908) · [#909](https://github.com/projectdiscovery/utils/pull/909) · [#910](https://github.com/projectdiscovery/utils/pull/910) · [#911](https://github.com/projectdiscovery/utils/pull/911) · [#905](https://github.com/projectdiscovery/utils/pull/905) |
| [mapcidr](https://github.com/projectdiscovery/mapcidr) | `-mi` now filters the output of `-c`, `-s`, `-si` and `-a` too, as `-fi` already did | [#978](https://github.com/projectdiscovery/mapcidr/pull/978) |
| [proxify](https://github.com/projectdiscovery/proxify) | Match-replace rules rewrite chunked request and response bodies whole instead of cutting them short | [#936](https://github.com/projectdiscovery/proxify/pull/936) |
| [naabu](https://github.com/projectdiscovery/naabu) | The cloud API key stays off other hosts on redirect | [#1966](https://github.com/projectdiscovery/naabu/pull/1966) |

**In review**

| Project | Contribution | PR |
| --- | --- | --- |
| [nuclei](https://github.com/projectdiscovery/nuclei) | The cloud API key stays off other hosts on redirect | [#9117](https://github.com/projectdiscovery/nuclei/pull/9117) |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Urdu sentence splitting for RAG, a Friendli LLM crash fix, and consistent Qdrant `NE`/`NIN` filters | [#24833](https://github.com/run-llama/llama_index/pull/24833) · [#24875](https://github.com/run-llama/llama_index/pull/24875) · [#24878](https://github.com/run-llama/llama_index/pull/24878) |
| [sarif](https://github.com/projectdiscovery/sarif) | SARIF reports no longer claim the scanned code lives in the scanner's own repository | [#11](https://github.com/projectdiscovery/sarif/pull/11) |
| [interactsh-web](https://github.com/projectdiscovery/interactsh-web) | The web client generates payload IDs that interactsh-server 1.4 accepts, so hits show up again, also for browsers that kept an old ID | [#262](https://github.com/projectdiscovery/interactsh-web/pull/262) · [#264](https://github.com/projectdiscovery/interactsh-web/pull/264) |
| [collaborator](https://github.com/projectdiscovery/collaborator) | Dependabot updates target the branch that exists, so they start arriving | [#22](https://github.com/projectdiscovery/collaborator/pull/22) |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | Trivy Operator findings stay matched across Kubernetes ReplicaSet rollouts, Trivy findings keep their CVSSv3 data next to CVSSv4, Aqua scores on a band edge get the right severity, and GitLab reports with CWE-79 style values import | [#17172](https://github.com/DefectDojo/django-DefectDojo/pull/17172) · [#17361](https://github.com/DefectDojo/django-DefectDojo/pull/17361) · [#17362](https://github.com/DefectDojo/django-DefectDojo/pull/17362) · [#17433](https://github.com/DefectDojo/django-DefectDojo/pull/17433), [#17467](https://github.com/DefectDojo/django-DefectDojo/pull/17467) |
| [syft](https://github.com/anchore/syft) | RPM files signed with SHA-512 keep their signature algorithm names, pip option lines in requirements.txt are no longer reported as errors, URL fragments like #egg= are kept, and bun.lock and pnpm-lock.yaml git and tarball packages get their right name | [#5826](https://github.com/anchore/syft/pull/5826) · [#5828](https://github.com/anchore/syft/pull/5828) · [#5829](https://github.com/anchore/syft/pull/5829) · [#5833](https://github.com/anchore/syft/pull/5833) · [#5834](https://github.com/anchore/syft/pull/5834) |
| [go-rpmdb](https://github.com/anchore/go-rpmdb) | Installed RPM packages signed with SHA-512 or EdDSA keep their signature algorithm names | [#54](https://github.com/anchore/go-rpmdb/pull/54) |
| [freeport](https://github.com/projectdiscovery/freeport) | Free ports can be found on a network interface and on IPv6 addresses | [#47](https://github.com/projectdiscovery/freeport/pull/47) |
| [useragent](https://github.com/projectdiscovery/useragent) | The safari filter picks Safari user agents again | [#287](https://github.com/projectdiscovery/useragent/pull/287) |
| [hmap](https://github.com/projectdiscovery/hmap) | The hybrid map scans each key once, with its current value | [#260](https://github.com/projectdiscovery/hmap/pull/260) |
| [trivy-checks](https://github.com/aquasecurity/trivy-checks) | The Dockerfile checks catch port 22 in every form docker build accepts, and judge each apt-get, dnf and zypper command on its own | [#740](https://github.com/aquasecurity/trivy-checks/pull/740), [#741](https://github.com/aquasecurity/trivy-checks/pull/741), [#745](https://github.com/aquasecurity/trivy-checks/pull/745), [#747](https://github.com/aquasecurity/trivy-checks/pull/747), [#748](https://github.com/aquasecurity/trivy-checks/pull/748), [#752](https://github.com/aquasecurity/trivy-checks/pull/752), [#753](https://github.com/aquasecurity/trivy-checks/pull/753) |
| [sbomqs](https://github.com/interlynk-io/sbomqs) | Valid SWHID and SHA-256 OmniBOR ids are no longer dropped from the SBOM quality score | [#851](https://github.com/interlynk-io/sbomqs/pull/851) |

---

### Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,react,nextjs,fastapi,nodejs,postgres,aws,docker,cpp&theme=dark" height="36" alt="Python, TypeScript, React, Next.js, FastAPI, Node.js, PostgreSQL, AWS, Docker, C++" />
</p>

| | |
| --- | --- |
| **Frontend** | React, Next.js, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI, Node.js, REST, WebSockets, SSE |
| **AI & data** | LangGraph, LiteLLM, RAG, PostgreSQL/pgvector, Supabase |
| **Cloud** | AWS, SST, Lambda, Docker, CI/CD |
| **Systems** | C++, C#, .NET, Android/JNI |

---

### Certifications

| Certification | Issuer | Issued | Credential ID |
| --- | --- | --- | --- |
| **Certified Ethical Hacker (CEH)** | EC-Council | Feb 2025 | [ECC7156920843](https://aspen.eccouncil.org/Certificate/Certificate?a=lXTXGuJCzho%2Bnr%2FXcU1isQ%3D%3D) |
| **Google Cybersecurity** | Google | Jan 2025 | [TO1GLOW37QFU](https://www.coursera.org/account/accomplishments/specialization/TO1GLOW37QFU) |
| **Google IT Support** | Google | Dec 2024 | [TBC31IXWYQOK](https://www.coursera.org/account/accomplishments/specialization/TBC31IXWYQOK) |

---

### Get in touch

<p align="center">
  <a href="https://abdullah-zulfiqar.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/-abdullah-zulfiqar-/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abdullahzulahmad6985@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center"><sub>Available for AI workflow integration, full-stack delivery and LLM evaluation work</sub></p>
