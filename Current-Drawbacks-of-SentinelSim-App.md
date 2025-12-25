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
