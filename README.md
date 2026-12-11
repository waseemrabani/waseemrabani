<h1 align="center">Hi, I'm Waseem 👋</h1>

<p align="center">
  <b>Senior Platform & DevOps Engineer · AWS · AI-assisted operations</b><br/>
  Helping teams build self-scaling, self-healing platforms, so developers ship in minutes and AI agents do the digging at 3 a.m.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kuala_Lumpur-🇲🇾-informational?style=flat-square" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>

---

### 🧠 What I'm working on

- **AI-assisted operations.** I write agent skills and MCP-connected workflows that investigate incidents, design and review CloudWatch alarms, and triage WAF and security reports. The repeatable parts of on-call go to agents, and engineers make the decisions.
- **Serverless CI on Lambda MicroVMs.** Ephemeral, single-job GitHub Actions runners that boot in seconds, run one job and terminate. No idle compute and no shared state.
- **Infrastructure as code.** CloudFormation and SAM for services, Terraform for shared infrastructure, and guardrails in CI so infrastructure changes get reviewed like application code.
- **Production reliability.** ECS autoscaling, CloudFront + WAF tuning, alarms that page only when something needs a person, and plain-language incident write-ups.

### 🚀 Featured project

**[github-runner-micro-vm](https://github.com/waseemrabani/github-runner-micro-vm)**: Ephemeral GitHub Actions self-hosted runners on **AWS Lambda MicroVMs**.

`workflow_job` webhook → API Gateway → Lambda → SQS → a fresh MicroVM per job, registered as a just-in-time runner.

- arm64 **and** x86_64 runner profiles, with or without Docker, in small / medium / large
- Org-level or repo-level runners from a single parameter
- Per-profile queue time, duration, outcome and in-VM resource peaks for right-sizing
- Least-privilege IAM pinned to exact image ARNs, deployed with plain CloudFormation

### 🛠️ Toolbox

| Area | Tools |
|---|---|
| **Cloud** | AWS: ECS/Fargate, Lambda & MicroVMs, API Gateway, SQS/SNS, CloudFront, WAF, Route 53, RDS, ElastiCache |
| **AI & agents** | Claude Code, agent skills, Model Context Protocol (MCP), Amazon Bedrock |
| **IaC** | CloudFormation, AWS SAM, Terraform |
| **CI/CD** | GitHub Actions, Buildkite, Jenkins, CodePipeline/CodeDeploy |
| **Containers** | Docker, ECS, ECR |
| **Observability** | CloudWatch (alarms, dashboards, Logs Insights), Datadog, Elastic APM, PagerDuty |
| **Languages** | Bash, JavaScript/Node.js, Python, HCL |

### 💡 How I work

- **Automate the toil, keep the judgement human.** Agents gather the evidence, and people make the call.
- **Pin it, scan it, review it.** Actions are pinned to commit SHAs and IaC is linted in CI. AI-written changes get the same review as human ones.
- **Alarms should mean something.** An alarm that never pages anyone shouldn't exist.

### 📫 Reach me

<!-- Add the links you want public: LinkedIn, blog, email -->
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-HANDLE)

<!--
Optional stats card (uncomment if you like it):
<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=waseemrabani&show_icons=true&hide_border=true&theme=transparent" />
</p>
-->
