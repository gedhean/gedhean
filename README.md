<div align="center">

# 🪐 Hi, I'm Gêdhean, but you can call me **Jedi**

**Staff Site Reliability Engineer** · Platform Engineering · Keeper of the nines

**90k req/s · 200k+ concurrent users · 99.95% availability · AWS bill cut ~50% · migration incidents → 0**

<a href="https://www.linkedin.com/in/gedhean/"><img src="https://img.shields.io/badge/LinkedIn-gedhean-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:gedhean@gmail.com"><img src="https://img.shields.io/badge/Email-gedhean%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.gedhean.dev"><img src="https://img.shields.io/badge/website-gedhean.dev-0B0D17?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
<a href="https://x.com/callmejedi42"><img src="https://img.shields.io/badge/@callmejedi42-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
<br>
<img src="https://img.shields.io/badge/status-open%20to%20remote%20roles-2ea44f?style=for-the-badge" alt="Open to remote roles">

</div>

---

## 📡 Mission log

| Metric | Result |
| --- | --- |
| 🌐 Traffic served | **90k requests/s** for **200k+ concurrent users** at **99.95%** availability on EKS + Istio |
| 🛠️ [Deeb](https://github.com/gedhean/deeb): self-service DB migrations (Go) | Used by **~100 engineers** and the DBAs. Migration-caused incidents **1–2/week → zero**, schema changes **hours → minutes**, no direct prod access |
| ⏱️ MTTR | **1 hour → 15 minutes** on customer-facing incidents (Prometheus, Grafana, OpenTelemetry) |
| 💸 Cloud spend | Led a cross-team cost program that cut the AWS bill by **~50%** at Flutter Brazil; **−60%** at Gocase, with no loss in reliability |
| 🤖 AI for ops | LLM troubleshooting agents with securely scoped AWS and Kubernetes tools: **50% faster** diagnosis |
| 🧭 Technical direction | AWS, Kubernetes, CI/CD and IaC standards for **8 teams, ~100 engineers, 100 microservices** |
| 🚨 Incident response | Defined and own the incident process; 24/7 on-call one week a month; mentored 4 new engineers |

## 🚀 About me

I'm an SRE who started as a Ruby on Rails developer, so I build platforms that developers can actually use on their own.

Today I run the platform behind Betnacional, one of Brazil's top betting products, at Flutter Brazil (Flutter Entertainment). Off-call, I'm usually looking up at the sky 🔭.

```yaml
apiVersion: human/v1
kind: Engineer
metadata:
  name: gedhean
  alias: jedi
spec:
  role: Staff Site Reliability Engineer
  experience: 7 years across software & infrastructure
  location: Fortaleza, Brazil (UTC-03:00), remote-only
  languages: [english (full professional), portuguese (native)]
  replicas: 1          # no autoscaling, sorry
  readinessProbe: ☕
```

## 🛠️ Tech stack

**Cloud & Platform**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(EKS)-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Crossplane](https://img.shields.io/badge/Crossplane-EF7B4D?style=flat-square&logoColor=white)

**IaC & Delivery**

![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD_(GitOps)-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Observability & Reliability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![SLOs](https://img.shields.io/badge/SLOs_%26_Error_Budgets-555555?style=flat-square)
![Incident Management](https://img.shields.io/badge/Incident_Management-B22222?style=flat-square)
![FinOps](https://img.shields.io/badge/FinOps-2ea44f?style=flat-square)

**Programming & Data**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## 🛰️ Trajectory

```text
2019 ──● Software Engineer (from intern) @ Gocase       Rails · Vue.js · PostgreSQL · Sidekiq
       │
2020 ──● Site Reliability Engineer @ Gocase             EKS · Black Friday scale · -60% AWS cost
       │
2022 ──● Senior SRE @ Flutter Brazil                    90k rps · 99.95% · MTTR 1h → 15min
       │
2025 ──● Staff SRE @ Flutter Brazil                     org-wide standards · Deeb · ~50% AWS cost cut
       │
 now ──◌ next mission: your team? 🚀
```

## 🔭 Featured work

| Project | What it is |
| --- | --- |
| 🔍 [**sql-reviewer**](https://github.com/gedhean/sql-reviewer) | Automated review of SQL schema changes, built on ANTLR-based parsers. The kind of guardrail I build into migration platforms. |
| 🌳 [**mysql-parser**](https://github.com/gedhean/mysql-parser) | MySQL parser based on ANTLR4. |
| 🧭 [**road-to-sre**](https://github.com/gedhean/road-to-sre) | My learning resources and notes on Site Reliability Engineering. |
| ⭐ [**react-no-content**](https://github.com/gedhean/react-no-content) | An SVG React component for empty states, from my frontend days (59+ ⭐). |

## 💼 Let's work together

I'm open to **remote** Staff/Senior **SRE**, **Platform Engineering** and **DevOps** roles. I'm based in Brazil (UTC-03:00), with full overlap with US East and EU afternoons, and I'm open to contractor or EOR arrangements. I can help your team:

- scale Kubernetes platforms to high traffic without dropping the nines,
- set up observability that actually shortens incidents,
- run a calm, blameless incident process,
- build self-service platforms and golden paths developers like using,
- cut the cloud bill without cutting reliability.

👉 **[Let's talk on LinkedIn](https://www.linkedin.com/in/gedhean/)** or **[email me](mailto:gedhean@gmail.com)**

<sub>My handle has **42** in it for a reason. Don't panic, and always carry a towel. 🐬 · "It works on my machine" is not an SLO.</sub>
