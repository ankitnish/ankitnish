<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:172554,100:0F766E&height=230&section=header&text=Ankit%20Nishad&fontSize=55&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Full%20Stack%20Developer%20%7C%20Backend%20Engineering%20%7C%20AI%20%26%20ML&descAlignY=55&descSize=17" width="100%" alt="Ankit Nishad"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Building+Full-Stack+Web+Applications;React+%7C+Node.js+%7C+TypeScript+%7C+PostgreSQL;Exploring+System+Design+and+Applied+AI;200%2B+LeetCode+Problems+Solved;Open+to+Software+Engineering+Opportunities" alt="About Ankit"/>
</a>

<br/>

<a href="https://www.linkedin.com/in/ankit-nishad-053296225/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:ankitn575@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/ankitnish">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://github.com/ankitnish/LeetCode-Problems">
  <img src="https://img.shields.io/badge/LeetCode-200%2B%20Solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Status-Open%20to%20Work-22C55E?style=flat-square" alt="Open to Work"/>
<img src="https://img.shields.io/badge/Graduation-May%202027-3B82F6?style=flat-square" alt="Graduation"/>
<img src="https://img.shields.io/badge/Location-Bhopal%2C%20India-8B5CF6?style=flat-square" alt="Location"/>

</div>

---

## 👨‍💻 About Me

I'm **Ankit Nishad**, a full-stack developer and final-year B.Tech Computer Science student specializing in Artificial Intelligence and Machine Learning at **RGPV Bhopal**.

I build web applications that combine interactive user interfaces, backend APIs, databases and machine learning services.

- 🔭 Currently building a **Smart Inventory & Supplier Network**.
- 🌱 Deepening my knowledge of **TypeScript, System Design and Backend Engineering**.
- 🧠 Solved **200+ LeetCode problems** while practicing DSA in Java.
- ⚙️ Interested in API design, database transactions and distributed systems.
- 🎓 Graduating in **May 2027**.
- 💼 Open to **Software Engineer, Full-Stack and Backend Developer** opportunities.
- 📫 Reach me at **[ankitn575@gmail.com](mailto:ankitn575@gmail.com)**.

---

## 🛠️ Technical Skills

### Programming Languages

<p>
  <img src="https://skillicons.dev/icons?i=java,js,ts,python&theme=dark" alt="Java, JavaScript, TypeScript, Python"/>
</p>

### Frontend Development

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind,bootstrap,vite&theme=dark" alt="Frontend technologies"/>
</p>

### Backend Development

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi&theme=dark" alt="Backend technologies"/>
</p>

### Databases & ORM

<p>
  <img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,prisma&theme=dark" alt="Database technologies"/>
</p>

### DevOps & Developer Tools

<p>
  <img src="https://skillicons.dev/icons?i=git,github,docker,linux,githubactions,postman,vscode,vercel&theme=dark" alt="Developer tools"/>
</p>

### Machine Learning & Testing

<p>
  <img src="https://skillicons.dev/icons?i=sklearn,vitest&theme=dark" alt="Machine learning and testing"/>
</p>

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

---

## 🚀 Featured Projects

### 01. Smart Inventory & Supplier Network

<a href="https://github.com/ankitnish/smart-inventory-supplier-network">
  <img src="https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"/>
</a>
<a href="https://github.com/ankitnish/smart-inventory-supplier-network/actions">
  <img src="https://img.shields.io/badge/CI_Pipeline-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="CI Pipeline"/>
</a>

A full-stack inventory and procurement platform that helps retailers manage stock, discover suppliers, forecast demand and automate purchasing workflows.

**Key features**

- Multi-role dashboards for shop owners, suppliers and administrators.
- Supplier discovery and price comparison.
- Batch-level inventory and product expiry tracking.
- Demand forecasting for 7, 14 and 30 days.
- Real-time notifications using Socket.IO.
- Transactional inventory updates and duplicate request prevention.
- Automated testing and continuous integration.

**Tech stack**

`Next.js` `TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `Redis` `FastAPI` `Docker`

<details>
<summary><b>🔍 Engineering challenge — Preventing duplicate stock updates</b></summary>

<br/>

When two delivery confirmation requests arrive simultaneously, inventory could accidentally increase twice.

I implemented a conditional database update inside a PostgreSQL transaction using Prisma.

The integration test verifies the following scenario.

| Operation | Inventory |
|---|---:|
| Initial stock | 5 |
| Incoming delivery | 25 |
| First confirmation | 30 |
| Duplicate confirmation | 30 |
| Subsequent retry | 30 |

The transaction ensures that the delivery creates only one stock movement.

**Explore the implementation**

- [Transaction logic](https://github.com/ankitnish/smart-inventory-supplier-network/blob/main/backend/src/modules/purchase-orders/po.service.ts)
- [Integration tests](https://github.com/ankitnish/smart-inventory-supplier-network/blob/main/backend/tests/integration/business-rules.test.ts)
- [CI workflow](https://github.com/ankitnish/smart-inventory-supplier-network/blob/main/.github/workflows/ci.yml)

</details>

<details>
<summary><b>🏗️ System Architecture</b></summary>

<br/>

```mermaid
flowchart TD
    A["Next.js Frontend"] --> B["Express REST API"]
    B --> C["PostgreSQL"]
    B --> D["FastAPI Forecasting Service"]
    B --> E["Socket.IO"]
    E <--> F["Redis"]
    E --> A
