<div align="center">

# Abdullah Zulfiqar

### Applied AI & Full-Stack Engineer

I build document-grounded AI assistants, multi-agent workflows, and the full-stack products around them.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://abdullah-zulfiqar.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/-abdullah-zulfiqar-/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullahzulahmad6985@gmail.com)

`Gujranwala, Pakistan (GMT+5)` · `Open to full-time remote AI and full-stack roles`

</div>

<!-- git-koi:start -->
<p align="center">
  <a href="https://github.com/yalongwastaken/git-koi">
    <img src="koi/koi.gif" width="256" alt="My animated koi, shaped by my public GitHub activity" />
  </a>
  <br />
  <sub>My GitHub activity, as a koi · updates daily</sub>
</p>
<!-- git-koi:end -->

## What I work on

| AI Workflow Integration | Full-Stack Product Delivery | LLM Evaluation & GPU Benchmarking |
| --- | --- | --- |
| Document-grounded assistants, RAG pipelines, multi-agent workflows, and API/CRM integrations. | Customer-facing applications and internal tools, including interfaces, APIs, databases, and deployment. | Reproducible comparisons of answer correctness, latency, and measured GPU energy on defined workloads. |

> **Galahad vs. vLLM on an NVIDIA A40:** median revisit latency fell from **3.29 s to 0.91 s**, with **19.5% less** measured GPU energy on the benchmark workload.

## Selected work

- **[Galahad vs. vLLM](https://abdullah-zulfiqar.vercel.app/portfolio/galahad-inference-benchmark):** NVIDIA A40 benchmark I designed and ran. Median revisit latency fell from 3.29 s to 0.91 s, with 19.5% less measured GPU energy on the benchmark workload. [Methodology and results](https://github.com/i-redspector/galahad-benchmark-results)
- **[Excedify, Enterprise PLM & APQP](https://abdullah-zulfiqar.vercel.app/portfolio/enterprise-cad-plm):** led full-stack development for manufacturing quality workflows, from requirements and bills of materials to risk reviews and approvals.
- **[Cool Breeze Cars](https://abdullah-zulfiqar.vercel.app/portfolio/cool-breeze-cars):** vehicle booking platform for a Seychelles car rental business. The client came back for fixes and a later upgrade.
- **[M3ATRON, Multi-Agent AI Tutor](https://abdullah-zulfiqar.vercel.app/portfolio/m3atron-ai-system):** led backend, database, and deployment for a team final-year project that streams answers grounded in course materials.
- **[AI Receptionist 2.0](https://abdullah-zulfiqar.vercel.app/portfolio/ai-receptionist-2-0):** voice and text receptionist prototype that checks availability, confirms bookings, and syncs appointments to HubSpot.
- **[Android UVC Camera Redirection](https://abdullah-zulfiqar.vercel.app/portfolio/android-uvc-camera):** Android module that routes system camera requests to an external USB camera on a Pixel 8a.

## Open source

Fixes I have sent upstream to the AI and security tools I work with. Each link shows the pull request's live status.

<p align="center">
  <img src="https://img.shields.io/badge/Merged-4-8957e5?style=for-the-badge&logo=github&logoColor=white" alt="4 pull requests merged" />
  <img src="https://img.shields.io/badge/In%20review-16-238636?style=for-the-badge&logo=github&logoColor=white" alt="16 pull requests in review" />
  <img src="https://img.shields.io/badge/Projects-10-0969da?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="10 projects" />
</p>

### ✅ Merged

| Project | What I fixed | Pull request |
| --- | --- | --- |
| [**LangBot**](https://github.com/langbot-app/LangBot) | **Workflow canvas speed:** a 400-step workflow now draws data links in about 2 ms instead of 318 ms<br>**Variable line routing:** an 800-step workflow now routes its variable lines in about 4 ms instead of 57 ms | [#3635](https://github.com/langbot-app/LangBot/pull/3635)<br>[#3766](https://github.com/langbot-app/LangBot/pull/3766) |
| [**nuclei-templates**](https://github.com/projectdiscovery/nuclei-templates) | **CVE-2020-7247:** the OpenSMTPD check now uses the standard SMTP port 25<br>**JavaScript templates:** the Dameng and Minecraft checks now run their pre-condition and code in one request | [#18383](https://github.com/projectdiscovery/nuclei-templates/pull/18383)<br>[#18532](https://github.com/projectdiscovery/nuclei-templates/pull/18532) |

### 🔍 In review

| Project | What I fixed | Pull request |
| --- | --- | --- |
| [**httpx**](https://github.com/projectdiscovery/httpx) | **Unsafe mode network policy:** `-unsafe` requests and redirects now respect `-deny` and `-exclude private-ips`<br>**Unsafe mode SNI:** `-unsafe` now sends the `-sni` name in the TLS handshake<br>**Unsafe mode cookies:** `-H` and `-sf` cookies are merged into one `Cookie` header | [#2928](https://github.com/projectdiscovery/httpx/pull/2928)<br>[#2930](https://github.com/projectdiscovery/httpx/pull/2930)<br>[#2931](https://github.com/projectdiscovery/httpx/pull/2931) |
| [**rawhttp**](https://github.com/projectdiscovery/rawhttp) | **Proxy fixes:** per-request proxies are used, proxy logins send the right header, SNI works through a proxy, and SOCKS5 proxies respect the timeout | [#594](https://github.com/projectdiscovery/rawhttp/pull/594)<br>[#595](https://github.com/projectdiscovery/rawhttp/pull/595)<br>[#596](https://github.com/projectdiscovery/rawhttp/pull/596)<br>[#597](https://github.com/projectdiscovery/rawhttp/pull/597) |
| [**LlamaIndex**](https://github.com/run-llama/llama_index) | **Urdu text splitting:** sentences now end on the Urdu full stop `۔` and question mark `؟`, so Urdu documents chunk cleanly for RAG<br>**Friendli LLM:** newer models no longer crash on `metadata`, with a new `context_window` option<br>**Qdrant vector store:** `NE` and `NIN` filters now treat missing and null keys the same way as the other stores | [#24833](https://github.com/run-llama/llama_index/pull/24833)<br>[#24875](https://github.com/run-llama/llama_index/pull/24875)<br>[#24878](https://github.com/run-llama/llama_index/pull/24878) |
| [**subfinder**](https://github.com/projectdiscovery/subfinder) | **API key leak:** source API keys no longer show up in error messages and debug logs when a request fails | [#2107](https://github.com/projectdiscovery/subfinder/pull/2107) |
| [**tlsx**](https://github.com/projectdiscovery/tlsx) | **Cancellable scans:** callers can stop a TLS connection, cipher scan or JARM probe with a context | [#1137](https://github.com/projectdiscovery/tlsx/pull/1137) |
| [**notify**](https://github.com/projectdiscovery/notify) | **Gotify token:** the token no longer follows redirects to another port or to plain HTTP | [#625](https://github.com/projectdiscovery/notify/pull/625) |
| [**simplehttpserver**](https://github.com/projectdiscovery/simplehttpserver) | **Directory listing crash:** `-py` listings no longer crash or mix files under many requests at once | [#245](https://github.com/projectdiscovery/simplehttpserver/pull/245) |
| [**nuclei-templates**](https://github.com/projectdiscovery/nuclei-templates) | **PII false positives:** the Danish CPR, Irish PPS and ISBN-10 patterns no longer match any long number | [#18557](https://github.com/projectdiscovery/nuclei-templates/pull/18557) |
| [**DefectDojo**](https://github.com/DefectDojo/django-DefectDojo) | **Trivy Operator parser:** findings stay matched across Kubernetes ReplicaSet rollouts, so reimports close fixed issues | [#17172](https://github.com/DefectDojo/django-DefectDojo/pull/17172) |

## Core stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,tailwind,py,fastapi,nodejs,postgres,supabase,aws,docker,githubactions,cpp,cs,dotnet,androidstudio&perline=8" alt="React, Next.js, TypeScript, Tailwind CSS, Python, FastAPI, Node.js, PostgreSQL, Supabase, AWS, Docker, GitHub Actions, C++, C#, .NET, Android" />
</p>

| Area | Technologies |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, Node.js, REST APIs, WebSockets, SSE |
| AI & Data | LangGraph, LiteLLM, RAG, PostgreSQL/pgvector, Supabase |
| Cloud & Delivery | AWS, SST, Lambda, Docker, CI/CD |
| Systems | C++, C#, .NET, Android/JNI |

## Education & certifications

- **BS Computer Science**, UMT Lahore (December 2026)
- **Certified Ethical Hacker (CEH)** · Google Cybersecurity · Google IT Support

## Work with me

Available for AI workflow integration, full-stack product delivery, and LLM evaluation projects.

<div align="center">

[Portfolio](https://abdullah-zulfiqar.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/-abdullah-zulfiqar-/) · [Email](mailto:abdullahzulahmad6985@gmail.com)

</div>
