<p align="center">
  <img src="./banner.svg" alt="Sushant Shinde — Java Backend Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://sushantshinde.tech"><img src="https://img.shields.io/badge/Portfolio-sushantshinde.tech-10b981?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sushantshinde-dev/"><img src="https://img.shields.io/badge/LinkedIn-sushantshinde--dev-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/Dfuse-exe/"><img src="https://img.shields.io/badge/LeetCode-Top%201%25%20(600+)-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://www.geeksforgeeks.org/profile/dfuse"><img src="https://img.shields.io/badge/GeeksforGeeks-Rank%202-2F8D46?style=flat-square&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
  <a href="mailto:sushant.165.shinde@gmail.com"><img src="https://img.shields.io/badge/Email-sushant.165.shinde%40gmail.com-18181b?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### About Me

Java Backend Engineer (**3+ years**) focused on **high-throughput microservices**, **Oracle & Aerospike internals**, **event-driven CDC pipelines**, and **production reliability**. Currently working on a high-scale telecom subscriber platform via **Softenger** (previously **Tech Mahindra**, enterprise insurance microservices).

- Building **Java 17 & Spring Boot** APIs measured end-to-end with JMeter, soak runs, and live prod telemetry
- Optimizing **Oracle** (JSON/OSON, MultiValue & GLOBAL partition indexes, bind variables, PL/SQL) and **Aerospike** (expressions, scans, dual-bin zero-breakage evolution)
- Hardening **Apache Kafka CDC**, **Solace PubSub+**, and **Azure Service Bus** pipelines for fault isolation and safe retries
- Consistent problem solver — **Top 1% on LeetCode (600+)** and **GeeksforGeeks Institute Rank 2 / 500+**
- Open to **Backend / SDE-2 roles** on high-scale product engineering teams

---

### Selected Production Impact

| Area | Measured Outcome | Context |
| :--- | :--- | :--- |
| **Profile & History APIs** | **`1,493.67 TPS` · `P95 11 ms` · `P99 19 ms`** | 5-min joint JMeter (`476,462` req, `0.00%` err, `50M+` rows/table, `99.98% < 100 ms`) |
| **Prepaid Profile Audit API** | **`1,335.85 req/s` · `P95 24.3 ms` soak** | `352,577` req 1-hr soak (`0` 5xx, `0` pool timeouts); MultiValue index fix **`443 s → 10 ms`** |
| **Product Audit Optimization** | **`P90 −23.8%` · `P95 −19.4%`** | Live prod ops (`84→64 ms` / `98→79 ms`); `≤50 ms` share **`54.9% → 72.8%`**, `100% HTTP 200` |
| **NoSQL Account Cleanup** | **`167.97M` records deleted overnight** | Double-guarded reverse deletion; `99.74–99.91%` reconciled; count query **`609.2 s → 0.002 s`** |
| **Quality & Test Discipline** | **`145/145` tests · `0` Checkstyle issues** | Multi-module Maven build across core audit services |
| **Async Document Pipeline** | **`−40%` processing time · `~90%` fewer transients** | Event-driven generation on Azure Service Bus (`5,000+` docs/day) with exponential backoff |

---

### Core Stack

**Languages:** `Java 17` · `SQL / PL-SQL` · `C++` · `JavaScript`  
**Backend:** `Spring Boot` · `Spring Data Aerospike` · `Spring JDBC` · `Spring Retry` · `Spring AOP` · `Jackson` · `LMAX Disruptor` · `Maven`  
**Databases:** `Oracle DB (JSON/OSON, Partitioning)` · `Aerospike (AQL, Expressions)` · `PostgreSQL` · `MySQL`  
**Messaging:** `Apache Kafka (CDC)` · `Solace PubSub+` · `Azure Service Bus`  
**Cloud & Quality:** `OpenShift (OCP)` · `Helm` · `Kubernetes` · `Docker` · `Jenkins` · `Checkstyle` · `JUnit / MockMvc` · `JMeter` · `Git`

---

### Selected Repositories

| Repository | Stack | What it covers |
| :--- | :--- | :--- |
| **[Uber-App-Backend](https://github.com/dfuseop-exe/Uber-App-Backend)** | `Java` · `Spring Boot` · `MySQL` · `JWT` | Ride-booking backend with driver allocation, dynamic fare calculation, refresh-token auth & wallet flows |
| **[Focus_Fitness_Application_Backend](https://github.com/dfuseop-exe/Focus_Fitness_Application_Backend)** | `Java` · `Spring Boot` | RESTful backend service architecture with clean layering and persistence |
| **[docker-jenkin-integration](https://github.com/dfuseop-exe/docker-jenkin-integration)** | `Java` · `Docker` · `Jenkins` | Containerized CI/CD pipeline integration example |
| **[DSABusted](https://github.com/dfuseop-exe/DSABusted)** | `C++` | Structured Data Structures & Algorithms practice (paired with 600+ LeetCode problems) |

---

### GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=dfuseop-exe&show_icons=true&hide_border=true&bg_color=0d1117&title_color=34d399&icon_color=38bdf8&text_color=cbd5e1" alt="Sushant's GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dfuseop-exe&layout=compact&hide_border=true&bg_color=0d1117&title_color=34d399&text_color=cbd5e1" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=dfuseop-exe&hide_border=true&background=0d1117&ring=34d399&fire=38bdf8&currStreakLabel=34d399&sideLabels=cbd5e1&dates=94a3b8" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=dfuseop-exe&label=Profile+Views&color=10b981&style=flat-square" alt="Profile Views" />
</p>

---

<p align="center">
  <sub>Note: Production metrics come from anonymized load tests, soak runs, and ops telemetry — no internal URLs, schemas, or client identifiers are published.</sub>
</p>
