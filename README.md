PATHLAB — Adaptive Learning Path Studio
<p align="center">
  <strong>A visual course authoring and adaptive learning platform for GLA University Mathura.</strong>
</p><p align="center">
  Design branching courses, configure learning paths, and simulate how students navigate learning content.
</p>Overview
PATHLAB is a frontend demonstration of an adaptive learning studio designed for faculty. It provides a visual workspace to build course structures, configure academic routing rules, manage learner profiles, and explore personalized learning journeys.

Instead of presenting a course as a fixed sequence, PATHLAB lets faculty visualize different routes students may take based on their learning progress.
Features
- Academic Dashboard — At-a-glance overview of courses, modules, and learners.
- GLA Course Catalogue — Browse and manage course information.
- Faculty Authoring Studio — Create and edit course structures in a visual workspace.
- Visual Course Graph — Build branching learning paths using draggable nodes and connected edges with React Flow.
- Student Profiles — View learner scores and learning pace.
- Adaptive Routing Rules — Configure rules that guide learners toward different modules.
- Journey Simulation — Simulate a learner's path through the course graph.
- Graph Validation — Identify graph structure issues and display validation feedback.
- Responsive Interface — Layout designed to adapt to different screen sizes.
Tech Stack
Technology	Role
HTML	Application structure
CSS	Styling, layouts, and responsive design
JavaScript	Interactions and application behavior
React	UI components and frontend state
React Flow	Node-based course graph editor


Demo Course
The project includes a sample course:

CSE-101: Programming Fundamentals
B.Tech Computer Science & Engineering · Semester II
Sample Learners
Learner	Score	Learning Pace	Sample Route
Aarav Sharma	28	Slow	Academic Support Lab
Meera Singh	56	Normal	Programming Lab Practice
Riya Verma	86	Fast	Extension: Problem Solving


Getting Started
Prerequisites
- Node.js
- npm
Installation
# Clone the repository
git clone <your-repository-url>

# Navigate to the project folder
cd <project-folder>

# Install dependencies
npm install

# Start the development server
npm run dev
Open the local development URL displayed in your terminal.
The available scripts may vary depending on the project's package configuration.

How It Works
1. Choose a course from the catalogue.
2. Build a learning graph by adding nodes and connecting course modules.
3. Configure adaptive rules to define how learners are routed.
4. Select a learner profile with a score and learning pace.
5. Run a simulation to see the learner's route through the course.
6. Review validation feedback to spot potential graph issues.
Project Structure
The frontend is organized around the interface, reusable React components, graph authoring, and styling. Exact folder names may vary based on the repository layout.
PATHLAB/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json
Screenshots
Add screenshots or GIF previews of the dashboard, course graph editor, and student journey simulation here.

<!-- Example:
<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="PATHLAB dashboard" width="80%">
</p>
-->Scope
PATHLAB is a frontend-focused academic demonstration. It uses the following technologies only:

HTML · CSS · JavaScript · React · React Flow

It does not include a backend, API server, database, authentication service, or server-side functionality.
Purpose
PATHLAB explores how visual course design and adaptive learning concepts can make academic learning paths easier to create, understand, and simulate.
<p align="center">
  Built as an academic project for GLA University Mathura.
</p>
