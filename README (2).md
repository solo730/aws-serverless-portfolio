# AWS Serverless Security-First Website

**Portfolio Case Study** · Built by [Stephen Matthews](https://linkedin.com/in/stephen-matthews-705983292) · [Solo730 Multimedia](https://github.com/solo730)

> A production-ready, security-first serverless website built entirely on AWS managed services — no servers, no exposed email addresses, no unnecessary attack surface.

📄 **[Download Full Case Study (PDF)](./Stephen_Matthews_AWS_Serverless_Portfolio_Case_Study.pdf)**

---

## Problem Statement

Small service businesses need a public website and contact form without:
- Exposing email addresses to scrapers and spam bots
- Running and maintaining servers
- Leaving the backend open to abuse

---

## Architecture Overview

### Frontend
| Service | Role |
|---|---|
| Amazon S3 | Static asset hosting |
| Amazon CloudFront | CDN + HTTPS enforcement |
| AWS ACM | SSL/TLS certificate management |

### Backend
| Service | Role |
|---|---|
| Amazon API Gateway | REST API endpoint |
| AWS Lambda (Python) | Form processing logic |
| Amazon DynamoDB | Serverless data storage |

### Security Controls
| Control | Implementation |
|---|---|
| Transport encryption | HTTPS enforced via CloudFront + ACM |
| CORS restrictions | API Gateway configured to allow-list origins only |
| Origin validation | Lambda validates request source before processing |
| Honeypot protection | Hidden form field traps automated bot submissions |
| Least-privilege IAM | Each service scoped to minimum required permissions |
| No client-side trust | All validation runs server-side; no reliance on browser enforcement |

---

## Security-First Design Philosophy

Security controls were built in from day one — not bolted on afterward. Key principles:

- **No public backend exposure** — API Gateway is the only public-facing endpoint
- **No email address exposure** — contact form submissions are processed server-side and never visible in page source
- **Defense in depth** — multiple independent controls (CORS + origin validation + honeypot) so no single bypass is sufficient
- **Least privilege throughout** — IAM roles scoped tightly to each Lambda function's specific needs

---

## Outcome

The resulting system is:
- ✅ **Scalable** — fully serverless, scales to zero when idle
- ✅ **Secure** — no exposed infrastructure, server-side validation throughout
- ✅ **Cost-efficient** — pay-per-use model with no idle server costs
- ✅ **Production-ready** — HTTPS, CORS, IAM, and honeypot protections all active

---

## Certifications & Background

This project demonstrates skills aligned with:
- **AWS Certified Cloud Practitioner** (CLF-C02)
- **AWS Partner** (since November 2024)

---

## Connect

- 🔗 GitHub: [github.com/solo730](https://github.com/solo730)
- 💼 LinkedIn: [linkedin.com/in/stephen-matthews-705983292](https://linkedin.com/in/stephen-matthews-705983292)
- 📺 YouTube: [@solo730knowsstuff](https://www.youtube.com/@solo730knowsstuff-ik4ht)
- 📧 solo730multimedia@solo730.com
