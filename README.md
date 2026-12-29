<p align="center">
  <img src="./banner.svg" alt="Sushant Shinde — Java Backend & Distributed Systems Engineer at Airtel" width="100%" />
</p>

<p align="center">
  <a href="https://sushantshinde.tech"><img src="https://img.shields.io/badge/PORTFOLIO-sushantshinde.tech-10b981?style=for-the-badge&logo=vercel&logoColor=06080d" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sushantshinde-dev/"><img src="https://img.shields.io/badge/LINKEDIN-sushantshinde--dev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/Dfuse-exe/"><img src="https://img.shields.io/badge/LEETCODE-TOP_1%25_(600%2B)-FFA116?style=for-the-badge&logo=leetcode&logoColor=06080d" alt="LeetCode" /></a>
  <a href="https://www.geeksforgeeks.org/profile/dfuse"><img src="https://img.shields.io/badge/GFG-RANK_2_%2F_500%2B-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
  <a href="mailto:sushant.165.shinde@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-18181b?style=for-the-badge&logo=gmail&logoColor=34d399" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-OPEN_TO_SDE--2_/_BACKEND_ROLES-0d121b?style=flat-square&labelColor=06080d&color=34d399" alt="Status" />
  <img src="https://img.shields.io/badge/CURRENT-AIRTEL_(VIA_SOFTENGER)-0d121b?style=flat-square&labelColor=06080d&color=38bdf8" alt="Current Role" />
  <img src="https://komarev.com/ghpvc/?username=dfuseop-exe&label=VIEWS&color=818cf8&style=flat-square&labelColor=06080d" alt="Profile Views" />
</p>

---

### `01 // PROFILE`

```yaml
engineer:    Sushant Shinde
role:        Java Backend & Distributed Systems Engineer (3+ yrs)
current:     Airtel (via Softenger) — High-Scale Telecom Platform
previous:    Tech Mahindra — Enterprise Insurance Microservices
location:    Pune, India (IST · UTC+5:30)
focus:
  - High-TPS Java 17 & Spring Boot APIs
  - Oracle (JSON/OSON, MultiValue & GLOBAL partition indexes, PL/SQL)
  - Aerospike (Expressions, TPS-throttled scans, dual-bin evolution)
  - Event-driven pipelines (Kafka CDC, Solace PubSub+, Azure Service Bus)
algorithms:  LeetCode Top 1% (600+ solved) · GeeksforGeeks Institute Rank 2
```

---

### `02 // ARCHITECTURE PATTERNS I WORK WITH`

```mermaid
flowchart LR
    C[Clients] --> GW[API Gateway]
    GW --> SB[Spring Boot · Java 17]
    SB -->|Live State| AS[(Aerospike)]
    SB -->|Audit & History| OR[(Oracle DB)]
    SB -->|Domain Events| K[Kafka CDC]
    K -->|Batch · Manual ACK| CO[Batch Consumer]
    CO -->|Bind-Var JDBC| OR
    CO -.->|Confirmed Write| DLQ[DLQ Quarantine]
```

> Generic architectural view — no internal URLs, schemas, repository names, or application identifiers are shown.

---

### `03 // MEASURED PRODUCTION & LOAD-TEST IMPACT`

<table>
  <thead>
    <tr>
      <th align="left">Domain</th>
      <th align="left">Measured Outcome</th>
      <th align="left">Engineering Context</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Audit &amp; History APIs</strong></td>
      <td><code>1,493.67 TPS</code> · <code>P95 11 ms</code> · <code>P99 19 ms</code></td>
      <td>5-min joint JMeter (<code>476,462</code> req, <code>0.00%</code> err, <code>50M+</code> rows/table, <code>99.98% &lt; 100 ms</code>)</td>
    </tr>
    <tr>
      <td><strong>Subscriber Profile API</strong></td>
      <td><code>1,335.85 req/s</code> · <code>443 s → 10 ms</code></td>
      <td>100-VU peak benchmark; 1-hr soak (<code>352,577</code> req, <code>P95 24.3 ms</code>, <code>0</code> 5xx); MultiValue index fix</td>
    </tr>
    <tr>
      <td><strong>Query &amp; JVM Optimization</strong></td>
      <td><code>P90 −23.8%</code> · <code>P95 −19.4%</code></td>
      <td>Live prod ops (<code>84→64 ms</code> / <code>98→79 ms</code>); <code>≤50 ms</code> share <code>54.9% → 72.8%</code>; <code>100% HTTP 200</code></td>
    </tr>
    <tr>
      <td><strong>NoSQL Lifecycle Purge</strong></td>
      <td><code>167.97M</code> records deleted</td>
      <td>Overnight double-guarded reverse deletion; <code>99.74–99.91%</code> Oracle reconciled; count <code>609.2 s → 0.002 s</code></td>
    </tr>
    <tr>
      <td><strong>Async Document Pipeline</strong></td>
      <td><code>−40%</code> latency · <code>~90%</code> fewer transients</td>
      <td>Event-driven PDF workflow on Azure Service Bus (<code>5,000+</code> docs/day) with exponential backoff</td>
    </tr>
    <tr>
      <td><strong>Engineering Quality</strong></td>
      <td><code>145/145</code> tests · <code>0</code> Checkstyle issues</td>
      <td>Multi-module Maven CI builds with JUnit &amp; MockMvc contract verification</td>
    </tr>
  </tbody>
</table>

---

### `04 // TECH ARSENAL`

<p>
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Oracle_DB-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle DB" />
  <img src="https://img.shields.io/badge/Aerospike-C1272D?style=flat-square&logo=aerospike&logoColor=white" alt="Aerospike" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Solace_PubSub+-00C895?style=flat-square&logoColor=white" alt="Solace PubSub+" />
  <img src="https://img.shields.io/badge/Azure_Service_Bus-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure Service Bus" />
  <img src="https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white" alt="OpenShift" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/JMeter-D22128?style=flat-square&logo=apachejmeter&logoColor=white" alt="JMeter" />
</p>

> **Additional engineering craft:** `Spring Data Aerospike` · `Spring JDBC` · `Spring Retry` · `Spring AOP` · `LMAX Disruptor` · `CompletableFuture` · `Custom Jackson Deserializers` · `Helm Charts` · `Checkstyle` · `OpenAPI / REST` · `PL/SQL`

---

### `05 // SELECTED PUBLIC REPOS`

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| **[Uber-App-Backend](https://github.com/dfuseop-exe/Uber-App-Backend)** | `Java` · `Spring Boot` · `MySQL` · `JWT` | Ride-booking API with driver allocation, dynamic fares, refresh-token auth & wallet |
| **[Focus_Fitness_Application_Backend](https://github.com/dfuseop-exe/Focus_Fitness_Application_Backend)** | `Java` · `Spring Boot` | Layered REST backend service with clean domain separation |
| **[docker-jenkin-integration](https://github.com/dfuseop-exe/docker-jenkin-integration)** | `Java` · `Docker` · `Jenkins` | Containerized CI/CD integration workflow |
| **[DSABusted](https://github.com/dfuseop-exe/DSABusted)** | `C++` | Structured DSA practice alongside 600+ LeetCode problems |

---

### `06 // TELEMETRY & ACTIVITY`

<p align="center">
  <img height="162" src="https://github-readme-stats.vercel.app/api?username=dfuseop-exe&show_icons=true&hide_border=true&bg_color=06080d&title_color=34d399&icon_color=38bdf8&text_color=cbd5e1" alt="GitHub Stats" />
  <img height="162" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dfuseop-exe&layout=compact&hide_border=true&bg_color=06080d&title_color=34d399&text_color=cbd5e1" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=dfuseop-exe&hide_border=true&background=06080d&ring=34d399&fire=38bdf8&currStreakLabel=34d399&sideLabels=cbd5e1&dates=94a3b8" alt="GitHub Streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=dfuseop-exe&bg_color=06080d&color=cbd5e1&line=34d399&point=38bdf8&area=true&area_color=10b981&hide_border=true&radius=8" alt="Contribution Activity Graph" />
</p>

---

<p align="center">
  <sub>Anonymized metrics from load tests, soak runs, and live production ops — no internal repositories, application names, schemas, or client identifiers disclosed.</sub>
</p>
