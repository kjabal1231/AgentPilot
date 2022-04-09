# AgentPilot

**System that manages agent workflows, execution logic, and real-time state interaction for sophisticated task completion.**

AgentPilot is a comprehensive system designed to streamline and manage the lifecycle of autonomous agent tasks. It provides robust mechanisms for defining complex workflows, executing logical tasks, managing the state of execution in real-time, and integrating sophisticated input/output capabilities.

## Features

*   **Workflow Management:** Facilitates the definition, routing, and execution of complex agent workflows.
*   **Real-time State Interaction:** Maintains accurate, real-time state tracking across all operations.
*   **Skill and Action Execution:** Provides core logic for resolving agent skills, triggering code actions, and executing defined task steps.
*   **Data Persistence:** Handles schema definition, database operations, and reporting for comprehensive history and state logging.
*   **Input Handling:** Manages various input types, including custom inputs, terminal processing, and dynamic data parsing, ensuring flexible agent interaction.
*   **Visualization and Reporting:** Includes components for rendering results, creating reports (e.g., cloud cost reports), and real-time status display.
*   **Extensibility:** Built with modular components supporting diverse input methods, data fetching, and output generation processes.

## Setup

### Prerequisites

*   Node.js (LTS recommended)
*   NPM or Yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/kjabal1231/AgentPilot.git
    cd AgentPilot
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Set up the development environment tools:
    ```bash
    npm run monorepo_setup.ts
    ```

To run tests:
```bash
npm run test
```

## Usage

The system is designed to be interacted with via defined workflows. Core functionalities include:

1.  **Workflow Definition:** Defining a sequence of tasks and logical steps for an agent to execute.
2.  **State Observation:** Monitoring the execution state, status, and data flow in real-time.
3.  **Skill Integration:** Utilizing configured code action providers and skill resolvers to execute specialized functions.
4.  **Persistence Layer:** Relying on defined schema definitions and database operations to store workflow state and results reliably.
5.  **Reporting:** Generating reports and metrics based on agent activity and resource consumption.