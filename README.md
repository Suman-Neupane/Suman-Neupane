# Hi, I'm Suman Neupane 👋
**M.Sc. Software Engineering Student in Germany | Aspiring AWS Cloud & DevOps Engineer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suman-neupane/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Website-blue?style=flat&logo=google-chrome&logoColor=white)](https://sumannpn.com.np)
[![Email](https://img.shields.io/badge/Email-itsmesumannpn%40gmail.com-red?style=flat&logo=gmail&logoColor=white)](mailto:itsmesumannpn@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Suman--Neupane-black?style=flat&logo=github&logoColor=white)](https://github.com/Suman-Neupane)

I am building a strong foundation in AWS cloud infrastructure, Linux, Docker, and Python automation. Right now, I focus on **learning from first principles**: understanding how core AWS services fit together, practicing least-privilege security and cost awareness from day one, and testing architectures locally before deploying to the cloud.

📍 **Based in:** Germany (default target region: `eu-central-1` / Frankfurt)  
🎯 **Targeting:** Cloud Engineering / DevOps (*Werkstudent* & Junior Roles)  
📜 **Certifications & Prep:** AWS Certified Cloud Practitioner (CLF-C02 — final exam prep)

---

## 🚀 Current Focus & Active Roadmap

### In Progress — Project 1: Serverless Event-Driven Order & Audit API
*Building an end-to-end local-first backend workflow to practice core AWS APIs, decoupling, and automated testing at zero cost.*

- **Local Cloud Setup:** Running **AWS Emulator** in Docker on Debian Linux (`127.0.0.1:9297`) with AWS CLI v2 and `boto3` to test workflows locally before deploying short-lived stacks to AWS.
- **Core Architecture:** Storing order records in **Amazon DynamoDB**, writing JSON audit receipts to **Amazon S3**, and decoupling async processing with **Amazon SQS**.
- **Engineering Hygiene:** Structuring code with Python virtual environments, tracked dependencies (`requirements.txt`), error handling, and planned `pytest` integration tests.
- **Next Milestone:** Packaging the cloud deployment (API Gateway, Lambda, DynamoDB, S3, SQS, and least-privilege IAM roles) with **Terraform**.

### Planned Next
- **Project 2 — Modular Terraform 3-Tier AWS VPC:** Multi-AZ networking (`eu-central-1`), chained Security Groups, stateless NACL ephemeral port rules, and **GitHub Actions (OIDC)** with **Checkov** / **tflint** checks.
- **Project 3 — Containerized FastAPI Microservice:** Multi-stage non-root **Docker** builds, **Trivy** scanning, local **Prometheus + Grafana** metrics, and **ECR / ECS Fargate** IaC with CloudWatch retention controls.

---

## 🛠️ Current Toolkit & Learning Stack

| Area | Current Skills (Hands-On / Studied) | Next Up (Roadmap) |
| :--- | :--- | :--- |
| **AWS Cloud** | S3, DynamoDB, SQS, IAM, VPC basics, Billing/FinOps, Shared Responsibility Model | Lambda, API Gateway, ECR, ECS Fargate, CloudWatch |
| **Systems & Tooling** | Debian Linux CLI, Git & GitHub, Docker basics, AWS CLI v2 | Modular Terraform, `tflint`, Checkov |
| **Programming** | Python (functions, dicts, JSON, `try/except`, `os.environ`, `boto3` basics) | `pytest` integration testing, FastAPI |
| **CI/CD & Security** | Least-privilege IAM concepts, Budgets & Cost Anomaly Detection | GitHub Actions with OIDC, Trivy scanning |

---

## 💡 How I Learn & Build
1. **Local-First & Cost-Conscious:** Emulate and test locally first so I can break things, learn fast, and avoid unnecessary cloud spend.
2. **Fundamentals Before Frameworks:** Master core networking (NACLs, Security Groups, subnets), IAM policies, and Linux basics before jumping into heavy orchestration stacks.
3. **Document Everything Clearly:** Keep repositories reproducible with tracked dependencies, clean `README.md` guides, and architecture diagrams.

---

### 📬 Connect With Me
- **LinkedIn:** [linkedin.com/in/suman-neupane](https://www.linkedin.com/in/suman-neupane/)
- **Portfolio:** [sumannpn.com.np](https://sumannpn.com.np)
- **Email:** [itsmesumannpn@gmail.com](mailto:itsmesumannpn@gmail.com)
