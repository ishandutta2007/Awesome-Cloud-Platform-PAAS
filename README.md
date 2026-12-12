# Awesome-Cloud-Platform-PAAS

# Top Cloud Platform (PaaS) Tools Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Platform (PaaS)

> 🌟 A curated directory of leading Cloud Platform-as-a-Service (PaaS) providers, Git-push & Edge Application Clouds, and open-source self-hosted PaaS (`Coolify`, `Dokploy`, `CapRover`, `Dokku`, `KubeSphere`, `OKD`, `Cloud Foundry`, `Flynn`, `Piku`) and Buildpack/Serverless runtimes (`Cloud Native Buildpacks`, `Knative`, `OpenFaaS`) repositories.

---

## 📌 Overview

Modern **Cloud Platform-as-a-Service (PaaS)** providers abstract away underlying servers, VPC networking, OS patching, TLS certificates, and load balancers—allowing developers to deploy full-stack web apps, APIs, background workers, and databases directly via `git push` or container registries with zero infrastructure toil.

This repository tracks the modern Cloud Platform (PaaS) ecosystem across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Managed application clouds, frontend/edge PaaS, and enterprise developer platforms (e.g., AWS Elastic Beanstalk & App Runner, Google App Engine & Cloud Run, Intuit Cloud Platform, Salesforce Heroku, Vercel, DigitalOcean App Platform, Netlify, Render, Railway, Fly.io).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted Heroku/Vercel/Render alternatives (`Coolify`, `Dokploy`, `CapRover`, `Dokku`, `Piku`, `Ptah.sh`, `Kubero`), enterprise Kubernetes PaaS (`OKD / OpenShift`, `KubeSphere`, `KubeVela`, `Cloud Foundry`), Cloud Native Buildpacks (`Paketo`, `Nixpacks`, `Railpack`), and serverless/edge PaaS runtimes (`Knative`, `OpenFaaS`, `Spin`).

---

## 📑 Table of Contents

- [💡 Core Cloud Platform (PaaS) Concepts](#-core-cloud-platform-paas-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Platform (PaaS) Concepts

| Concept / Layer | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **Git-Push Buildpacks & Zero-Config CI/CD** | `Cloud Native Buildpacks (CNB)` / `Nixpacks` -> OCI Containers | 🏗️ Automatically detecting language runtimes, compiling source code into hardened container images, and deploying with zero-downtime rollouts. |
| **Preview Environments & Edge Routing** | Ephemeral PR Environments + Global Anycast CDN & Auto-TLS | 🌐 Spinning up isolated full-stack preview URLs for every Git pull request with instant SSL and edge caching. |
| **Scale-to-Zero & MicroVM Isolation** | Firecracker MicroVMs & Event-Driven Container Autoscaling | ⚡ Running workloads close to users across global regions while scaling idle services down to zero to optimize compute spend. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud Platform-as-a-Service (PaaS) market exceeds **$165 billion+** in 2026 and is projected to surpass **$380 billion by 2033** (**12.8%+ CAGR**), driven by AI application hosting, ephemeral preview environments, and developer experience (DX) consolidation. Hyperscale and modern developer clouds (**AWS Elastic Beanstalk**, **Google App Engine**, **Heroku**, **Vercel**, **Netlify**, **DigitalOcean App Platform**, **Render**, **Railway**, **Fly.io**, **Intuit Cloud Platform**) lead commercial adoption, while self-hosted open-source PaaS platforms (**Coolify**, **Dokploy**, **CapRover**, **Dokku**, **Knative**, **OKD**) let teams run a Heroku/Vercel-grade developer experience on any $5 VPS or bare-metal cluster.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Platform-as-a-Service (PaaS) providers across enterprise, full-stack, and edge deployment categories. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Runtimes & Services | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[AWS Elastic Beanstalk (& App Runner)](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Managed PaaS orchestrating EC2, Auto Scaling, ELB, and RDS deployments directly from source code ZIPs or Docker images. | Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker; VPC, CloudWatch & RDS integration | **Pay-as-you-go** (Elastic Beanstalk orchestration is **$0**; pay only underlying EC2/EBS/ELB resources) | **Permanent Free Tier**: Beanstalk control plane is **free forever** (+750 hrs/mo EC2 `t2.micro`/`t3.micro` for 12 mos) |
| **[Google App Engine (& Cloud Run)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Pioneering fully managed serverless PaaS supporting automatic traffic splitting, versioning, memcache, and scale-to-zero instances. | Python, Node.js, Java, Go, PHP, Ruby, .NET, Custom Docker runtimes; Cloud SQL & Datastore | **Pay-as-you-go** (Standard F1 instances from **~$0.05/hr**; Flexible environment metered by vCPU/RAM) | **Permanent Free Tier**: **28 instance-hours/day** (F1 instances) + **1 GB outbound transfer/day** free forever |
| **[Salesforce Heroku](https://heroku.com)** | **~$250B+ Parent Market Cap** (NYSE: CRM) | 💜 The iconic developer PaaS offering `git push` buildpack deploys, Review Apps, Heroku Postgres/Redis, and 200+ managed add-ons. | Node.js, Python, Ruby, Java, Go, PHP, Scala, Clojure, Docker; Heroku Postgres, Key-Value Store | **$5/month** (Eco Dynos pool; Basic **$7/mo**; Standard from **$25/mo**; Managed Postgres from **$5/mo**) | **No permanent free tier** (Student GitHub Pack credits available); usage-metered Eco/Basic entry plans |
| **[Intuit Cloud Platform (IKS / Modern SaaS PaaS)](https://intuit.com)** | **~$175B+ Parent Market Cap** (NASDAQ: INTU) | 📗 Internal & ecosystem cloud-native PaaS built on Kubernetes, Argo CD, and AI-driven paved roads powering TurboTax, QuickBooks, and Mailchimp. | Kubernetes, Argo GitOps, Java/Spring, Node.js, Python, Intuit Developer App Platform APIs | **Ecosystem / Enterprise** (Intuit Developer Sandbox free; production app marketplace revenue-share/tiers) | **Permanent Free Tier**: **Intuit Developer Platform** sandbox & API testing environments free forever |
| **[Vercel](https://vercel.com)** | **$3.25B+ Valuation** ($563M+ raised, Series E unicorn) | ▲ Frontend Cloud and serverless PaaS created by the Next.js team featuring global Edge Network, ISR, Fluid Compute, and instant PR previews. | Next.js, React, SvelteKit, Nuxt, Astro, Node.js, Python, Edge Middleware, Vercel Postgres/Blob | **$20/user/month** (Pro plan including $20 usage credit + 1 TB bandwidth; Enterprise custom-quoted) | **Permanent Free Tier**: **Hobby plan** free forever (100 GB bandwidth, serverless functions & unlimited previews) |
| **[DigitalOcean App Platform](https://digitalocean.com)** | **~$3B–$4B+ Public Market Cap** (NYSE: DOCN) | 🌊 Fully managed PaaS building and scaling web apps, APIs, static sites, and background workers directly from GitHub/GitLab repos. | Node.js, Python, Go, PHP, Ruby, Java, Rust, Docker; Managed PostgreSQL, MySQL, Redis, Valkey | **$5/month** (Basic container: 512 MB RAM, 1 shared vCPU; Professional tiers from **$12/month**) | **Permanent Free Tier**: Up to **3 static sites** with global CDN & auto-SSL free forever |
| **[Netlify](https://netlify.com)** | **~$2B Valuation** ($212M+ raised, Series D unicorn) | 💠 Modern web platform and composable PaaS uniting Git-triggered builds, Serverless/Edge Functions, Netlify Blobs, and instant rollbacks. | Astro, Next.js, Gatsby, Nuxt, SvelteKit, Remix, Hugo, Node.js/Deno Edge Functions | **$19/member/month** (Pro plan with 1 TB bandwidth & 25K build minutes; Enterprise custom-quoted) | **Permanent Free Tier**: **Starter plan** free forever (100 GB bandwidth/mo, 300 build mins/mo & serverless functions) |
| **[Render](https://render.com)** | **~$500M+ Est. Valuation** ($78M+ raised, Series B; Bessemer & Addition) | ⬛ Unified cloud PaaS for hosting web services, static sites, cron jobs, private services, managed PostgreSQL, and Redis with zero DevOps. | Node.js, Python, Ruby, Go, Rust, Elixir, Docker; Managed PostgreSQL, Key Value (Redis), Persistent Disks | **$7/month** (Starter Web Service: 512 MB RAM; Managed Postgres from **$7/mo**; Pro **$19/user/mo**) | **Permanent Free Tier**: **Free Web Services** (750 hrs/mo, spins down on idle), **Free Static Sites** & 30-day Free Postgres |
