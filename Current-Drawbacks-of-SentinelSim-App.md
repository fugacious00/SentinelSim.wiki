# **Technical Limitations**

**1.	Streamlit Architecture Issues**
* 	Full script re-runs: Every user interaction triggers complete app re-execution, causing performance bottlenecks
* 	Stateless nature: No persistent state management between interactions
* 	Single-server limitation: Cannot handle multiple concurrent users efficiently
* 	Memory inefficiency: Caching large objects can cause memory issues

**2.	Scalability Problems**
* 	Limited concurrent users: Streamlit apps struggle with high traffic
* 	Performance degradation: Complex simulations slow down with multiple users
* 	Resource intensive: Each user session consumes significant server resources

**3.	Mobile & UX Issues**
* 	Poor mobile responsiveness: Interface elements appear cramped on smaller screens
* 	Touch interaction problems: Not optimized for mobile touch interfaces
* 	Limited layout control: Constrained to Streamlit's vertical flow layout

# **Functional Limitations**

**1.	Simulation Realism**
* 	Static emergency scenarios: No dynamic, evolving emergency situations
* 	Limited interaction types: Basic alert placement without realistic response simulation
* 	No time-based scenarios: Missing real-time emergency progression

**2.	Educational Value**
* 	Simplified responses: ProtegoAI provides generic guidance rather than scenario-specific training
* 	No assessment system: Missing quizzes or progress tracking
* 	Limited scenario variety: Only basic emergency types covered

**3.	Integration Issues**
* 	No real emergency system integration: Completely isolated from actual emergency services
* 	Limited data export: Cannot export training results or certificates
* 	No multi-user collaboration: Individual training only, no team scenarios

# **ARCHITECTURE TARGET**
**SentinelSim (post-Streamlit)**
* Front-end: Next.js 14 + TypeScript + Tailwind + Leaflet GL JS (live map)
* Back-end: FastAPI – REST + WebSocket /ws/drill/{id} for push alerts & PA announcements
* DB: Postgres (users, scenarios, audit log) + Redis (live drill state, presence)
* AI: OpenAI GPT-4 with scenario-specific system cards; token-budget per drill
* Auth: JWT cookie, RBAC roles (student, teacher, auditor), FERPA-compliant data-residency selector (US-East / EU-West)
* Storage: S3 for floor-plans & PDF reports; signed-URL upload, server-side encryption
* Integrations: Clever / ClassLink roster sync, SCORM 1.2 & xAPI export, PDF certificate generator
* DevOps: Docker builds (amd64 + arm64), GitHub Actions → Azure Container Apps (autoscale 0-10), load-test with Locust (p95 < 800 ms), Sentry + Azure Monitor for observability


## **MIT License**
Copyright (c) 2025 SentinelSim Contributors  

### **DISCLAIMER**
SentinelSim is an educational simulation tool for safety-training purposes only. It does NOT connect to real emergency services and must never be used for live emergency response. Always dial your local emergency number (e.g., 911, 112) in an actual crisis. By using this software you agree that the authors and contributors are not liable for any damages, losses, or legal consequences that may result from its use.
