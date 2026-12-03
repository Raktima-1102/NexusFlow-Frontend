# NexusFlow — Visual Workflow Builder & IoT Monitoring Dashboard

A React-based visual workflow builder and IoT monitoring dashboard designed to create, manage, and simulate sensor-based automation workflows.

NexusFlow provides an interactive workspace where users can build workflows using connected nodes, monitor simulated sensor readings, manage alerts, and explore workflow execution.

## Features

### Visual Workflow Builder
- Interactive drag-and-drop workflow canvas.
- Create and connect Sensor Input, Data Processing, and Alert Generation nodes.
- Edit node names, descriptions, and configuration settings.
- Add, move, connect, and delete workflow nodes.
- Save, reset, and validate workflows.

### Live Sensor Monitoring
- Simulated temperature sensor readings.
- Automatic temperature updates.
- Start and stop monitoring.
- Live monitoring statistics.

### Alert Management
- Temperature-based alert generation.
- Configurable alert thresholds.
- Severity-based alert management.
- Alert statistics and monitoring status.

### Workflow Execution
- Frontend workflow execution simulation.
- Workflow node and connection tracking.
- Execution history and status information.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend development |
| Vite | Development and build tool |
| JavaScript | Application logic |
| CSS | Styling and responsive layouts |
| React Flow (`@xyflow/react`) | Interactive workflow canvas |
| Lucide React | Icons |
| Local Storage | Saving workflow data locally |

## Project Structure

```text
NexusFlow-Frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── AlertManagement.jsx
│   │   ├── LiveSensorMonitoring.jsx
│   │   ├── Sidebar.jsx
│   │   ├── StatCard.jsx
│   │   ├── Topbar.jsx
│   │   ├── WorkflowCanvas.jsx
│   │   ├── WorkflowExecution.jsx
│   │   └── WorkflowNodes.jsx
│   ├── pages/
│   │   └── Dashboard.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites
- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Raktima-1102/NexusFlow-Frontend.git
```

Navigate into the project:

```bash
cd NexusFlow-Frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### Production Build

```bash
npm run build
```

## My Contribution

**Role: Frontend Developer**

As a frontend developer on the NexusFlow team, I worked on building the user interface and interactive workflow experience.

My contributions include:

- Setting up the React + Vite frontend.
- Developing the dashboard layout and navigation.
- Building the interactive workflow editor using React Flow.
- Creating custom sensor, processing, and alert nodes.
- Implementing node configuration and workflow interactions.
- Developing simulated live sensor monitoring.
- Building temperature-based alert management.
- Creating the frontend workflow execution interface.
- Connecting dashboard statistics with monitoring and alert components.

## Project Notes

This repository contains my frontend contribution to the collaborative NexusFlow internship project.

Sensor readings, alert generation, and workflow execution in this frontend are simulated. Backend API and database integration are separate team responsibilities and are not represented as completed functionality here.

## Team Project

**NexusFlow — Infotact Solutions Internship Project**

Developed collaboratively as part of a team project.

## Live Demo

[View Live Website](https://nexus-flow-frontend-orcin.vercel.app/)

## Links

- **Live Demo:** https://nexus-flow-frontend-orcin.vercel.app/
- **GitHub Repository:** https://github.com/Raktima-1102/NexusFlow-Frontend
- **GitHub Profile:** https://github.com/Raktima-1102

## Author

**Raktima Paul**

- GitHub: [@Raktima-1102](https://github.com/Raktima-1102)
- Project Repository: [NexusFlow-Frontend](https://github.com/Raktima-1102/NexusFlow-Frontend)

---

*Built with React, creativity, and a passion for developing interactive digital experiences.*
