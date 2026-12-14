<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:172554,100:0F766E&height=230&section=header&text=Ankit%20Nishad&fontSize=55&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Full%20Stack%20Developer%20%7C%20Backend%20Engineering%20%7C%20AI%20%26%20ML&descAlignY=55&descSize=17" width="100%" alt="Ankit Nishad"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Building+Full-Stack+Web+Applications;React+%7C+Node.js+%7C+TypeScript+%7C+PostgreSQL;Exploring+System+Design+and+Applied+AI;Building+Reliable+Backend+Systems;Open+to+Software+Engineering+Opportunities" alt="About Ankit"/>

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

<br/><br/>

<img src="https://img.shields.io/badge/Status-Open%20to%20Work-22C55E?style=flat-square" alt="Open to Work"/>
<img src="https://img.shields.io/badge/Graduation-May%202027-3B82F6?style=flat-square" alt="Graduation"/>
<img src="https://img.shields.io/badge/Location-Bhopal%2C%20India-8B5CF6?style=flat-square" alt="Location"/>

</div>

---

## 👨‍💻 About Me

I'm **Ankit Nishad**, a full-stack developer and final-year B.Tech Computer Science student specializing in Artificial Intelligence and Machine Learning at **RGPV Bhopal**.

I build end-to-end web applications that combine intuitive user interfaces, backend APIs, database systems and machine learning services.

- 🔭 Currently building a **Smart Inventory & Supplier Network**.
- 🌱 Deepening my knowledge of **TypeScript, System Design and Backend Engineering**.
- ⚙️ Interested in API design, database architecture and distributed systems.
- 🤖 Exploring AI integration and intelligent automation.
- 🐳 Working with Docker, automated testing and CI/CD.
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

**Key Features**

- Multi-role dashboards for shop owners, suppliers and administrators.
- Supplier discovery and price comparison.
- Batch-level inventory and product expiry tracking.
- Demand forecasting for 7, 14 and 30 days.
- Real-time notifications using Socket.IO.
- Transactional inventory updates and duplicate request prevention.
- Automated testing and continuous integration.

**Tech Stack**

`Next.js` `TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `Redis` `FastAPI` `Docker`

<details>
<summary><b>🔍 Engineering Highlights</b></summary>

<br/>

I implemented conditional database updates inside PostgreSQL transactions using Prisma to prevent duplicate inventory updates during concurrent requests.

The integration test verifies the following scenario.

| Operation | Inventory |
|---|---:|
| Initial stock | 5 |
| Incoming delivery | 25 |
| First confirmation | 30 |
| Duplicate confirmation | 30 |
| Subsequent retry | 30 |

The transaction ensures that each delivery creates only one stock movement.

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
    E --> F["Redis"]
    E --> A
```

</details>

---

### 02. AQIFlow — Air Quality Monitoring & Prediction

<a href="https://github.com/ankitnish/AQIFlow">
  <img src="https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"/>
</a>
<a href="https://github.com/ankitnish/AQIFlow/blob/main/ml-service/train_model.py">
  <img src="https://img.shields.io/badge/ML_Model-FF6F00?style=for-the-badge&logo=python&logoColor=white" alt="ML Model"/>
</a>

A full-stack air quality monitoring application that combines environmental data, interactive geographical visualization and machine learning.

**Key Features**

- City-based air quality monitoring.
- Interactive maps using Leaflet.js.
- Historical air quality analytics.
- Random Forest and Ridge Regression models.
- FastAPI-based prediction service.
- PDF report generation and weather insights.

**Tech Stack**

`React` `Node.js` `Express` `MongoDB` `Python` `FastAPI` `Scikit-learn` `Leaflet.js`

<details>
<summary><b>🧠 Machine Learning Implementation</b></summary>

<br/>

I developed a separate Python service to train and serve machine learning models.

The prediction service combines two regression models to estimate AQI and simulate changes across multiple time intervals.

| Model | Weight |
|---|---:|
| Random Forest Regressor | 70% |
| Ridge Regression | 30% |

The application supports simulated predictions for 1, 3, 6, 12 and 24 hours ahead.

- [Model training](https://github.com/ankitnish/AQIFlow/blob/main/ml-service/train_model.py)
- [Prediction service](https://github.com/ankitnish/AQIFlow/blob/main/ml-service/main.py)

</details>

---

### 03. MeshPay — Peer-to-Peer Digital Wallet

<a href="https://github.com/ankitnish/MeshPay">
  <img src="https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"/>
</a>
<a href="https://mesh-pay-six.vercel.app/">
  <img src="https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Project website"/>
</a>

A MERN-based digital wallet demonstration that allows users to manage virtual balances, transfer test funds and review transaction history.

**Key Features**

- JWT-based authentication and authorization.
- Password hashing using bcrypt.
- Peer-to-peer wallet transfers.
- Balance validation and transaction history.
- Protected API routes.
- Responsive user dashboard.

**Tech Stack**

`React` `Node.js` `Express` `MongoDB Atlas` `JWT` `Tailwind CSS` `Vercel` `Render`

<details>
<summary><b>⚙️ Backend Implementation</b></summary>

<br/>

The backend validates sender and receiver accounts, checks available balances and prevents self-transfers.

- [Authentication controller](https://github.com/ankitnish/MeshPay/blob/main/server/controllers/authController.js)
- [Payment controller](https://github.com/ankitnish/MeshPay/blob/main/server/controllers/paymentController.js)
- [Payment routes](https://github.com/ankitnish/MeshPay/blob/main/server/routes/paymentRoutes.js)

</details>

---

## 📊 GitHub Analytics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=ankitnish&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=22D3EE&text_color=CBD5E1" alt="GitHub statistics"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ankitnish&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=CBD5E1&langs_count=8" alt="Most used languages"/>

<br/><br/>

<img width="70%" src="https://streak-stats.demolab.com?user=ankitnish&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=F97316&currStreakLabel=38BDF8" alt="GitHub streak"/>

</div>

---

## 📈 Contribution Activity

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=ankitnish&bg_color=0D1117&color=94A3B8&line=38BDF8&point=22D3EE&area=true&hide_border=true&custom_title=Contribution%20Graph" alt="GitHub contribution graph"/>

</div>

---

## 📚 Currently Learning

- **Backend Engineering** — API design, caching and database optimization.
- **System Design** — Scalability, load balancing and distributed systems.
- **TypeScript** — Type-safe full-stack application development.
- **DevOps** — Docker, CI/CD and deployment workflows.
- **Applied AI** — Integrating machine learning services into web applications.
- **AI Automation** — Intelligent workflows and AI-powered applications.

---

## 🤝 Let's Connect

<div align="center">

### Open to Software Engineering Opportunities

I'm interested in software development internships, entry-level engineering roles and open-source collaboration.

**Full Stack Development • Backend Engineering • MERN Stack • Applied AI**

<br/>

<a href="https://www.linkedin.com/in/ankit-nishad-053296225/">
  <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:ankitn575@gmail.com">
  <img src="https://img.shields.io/badge/Send_Me_An_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=ankitnish&label=Profile+Views&color=0EA5E9&style=flat-square" alt="Profile views"/>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F766E,50:172554,100:020617&height=120&section=footer" width="100%" alt="Footer"/>
