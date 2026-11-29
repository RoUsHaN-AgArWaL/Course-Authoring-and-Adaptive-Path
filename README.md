GLA University Mathura — PATHLAB
PATHLAB is a university-facing course authoring and adaptive learning studio for GLA University Mathura. It helps faculty visually create branching course graphs, define adaptive learning rules, manage student profiles, and simulate how different learners move through the same course.
What is included
The project includes:
- Academic Dashboard
- GLA Course Catalogue
- Faculty Authoring Studio built with React
- Visual course graph editor using React Flow
- Student Profiles
- Academic Routing Rules
- Student Journey Simulation
- Graph validation
It comes preloaded with CSE-101: Programming Fundamentals, mapped to B.Tech Computer Science & Engineering, Semester II, and editable sample learners:
- Aarav Sharma — score 28, Slow pace, routed through Academic Support Lab.
- Meera Singh — score 56, Normal pace, routed through Programming Lab Practice.
- Riya Verma — score 86, Fast pace, routed through Extension: Problem Solving.
The course graph, routing rules, and learner profiles can be managed within the frontend demo using its sample data.
Technology stack
- HTML
- CSS
- JavaScript
- React
- React Flow
Features
Academic Dashboard
Shows course, module, and learner overview information with a dashboard-style interface.
GLA Course Catalogue
Displays courses and provides an interface to view and manage course details.
Faculty Authoring Studio
Allows faculty to visually create and edit course structures using a node-based graph editor powered by React Flow.
Student Profiles
Provides editable learner profiles with scores and learning pace information.
Academic Routing Rules
Allows faculty to define and review adaptive rules used to determine a learner's next course module.
Student Journey Simulation
Simulates a learner's journey through the course graph based on their score, pace, and the configured routing rules.
Graph Validation
Checks the course graph for structural issues such as disconnected or unreachable modules and potential cycles, and displays validation feedback.
Getting started
Install the project's dependencies and start the frontend development environment using the scripts configured in the project.
npm install
npm run dev
Open the local URL shown in the terminal after the development server starts.
Architecture
PATHLAB is a frontend application built with React. HTML provides the app structure, CSS handles layout and styling, and JavaScript powers interactions and application behavior.

React Flow is used for the visual course authoring experience, including draggable nodes, connected edges, graph editing, and course journey visualization. The interface includes dashboard navigation, course and learner views, rule editing, simulation controls, graph validation, and responsive layouts.
Completed features
- Dashboard overview
- Course catalogue interface
- Course and learner management interfaces
- React Flow course graph authoring
- Node and edge editing
- Node-type styling
- Adaptive routing rule editor
- Student journey simulation interface
- Route highlighting
- Graph validation and warnings
- Responsive layout
- Loading, success, and error feedback
- Sample course and learner data
Limitations
This is a frontend demonstration project. Data is handled within the client-side demo and is not connected to a backend, database, authentication system, or multi-user service. Persistence across sessions depends on the client-side storage implementation, if configured.
Project purpose
PATHLAB demonstrates how faculty can design branching learning paths and visualize adaptive student journeys through an interactive, node-based course graph.
