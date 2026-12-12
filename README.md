# Simulator Bot

**English | [简体中文](README.zh-CN.md)**

## Mission

We accelerate the deployment of industrial automation scenarios by building intelligent agents that learn from real-world operations and use simulation to improve automation.

## Product definition

The intelligent agent is the core product. Simulation is the agent's modeling and experimentation foundation. The agent connects real operations to a virtual model, uses that model to evaluate future scenarios, and applies validated results to improve automation.

Connectors collect observations. The industrial world model binds them to equipment actions and material flows, reconstructs operating state, and calibrates behavior against production records. The agent reads this shared model to investigate a question and propose changes. The simulation platform runs the scenarios, and scenario evaluation compares predictions with actual outcomes. The agent uses that evidence to explain results and propose improvements.

The same model can describe one machine, a production area, or a plant. Equipment templates define actions and feedback signals. Instances bind those signals to field points. Routes, buffers, handoffs, and shared resources explain how one machine affects another. At plant level, orders and transfers connect production areas. Model validity depends on reproducing observed behavior and predicting outcomes.

## System architecture

```mermaid
flowchart LR
    R[Real automation systems] --> C[Industrial automation connectors]
    C --> D[Event retention and quality checks]
    D --> W[Industrial world model]
    C --> P[Agent platform]
    P --> A[Intelligent automation agent]
    W -->|scenario model and state| A
    W --> S[Simulation platform with selected engine]
    A -->|scenarios and plans| S
    S --> E[Scenario evaluation]
    W -->|observed production history| E
    E --> A
    E --> W
    A -->|validated actions| P
    P -->|controlled execution| C
```

The operating loop is:

**Observe real operations → map them into the world model → simulate future scenarios → compare predictions with actual results → improve the model and agent → release validated improvements through the agent platform.**

## Engineering projects

The engineering program consists of six projects with defined responsibilities:

| Project | Responsibility |
| --- | --- |
| `industrial-automation-connectors` | Connect PLC, MES, SCADA, robots, and other automation systems. Normalize telemetry, events, and available actions for upper layers. This project does not own agent reasoning, runtime, or permissions. |
| `industrial-world-model` | Define and maintain the shared model of equipment, processes, states, relationships, and constraints. Calibrate scenario models against real operating data, and expose them to agents and the simulation platform through a stable interface. |
| `simulation-platform` | Prefer SimPy for the discrete pilot. Combine snapshots, behavior models and paired inputs to compare policies. |
| `automation-agent` | Read scenario states, relationships, and constraints through the world-model interface. Implement the core intelligence: understand scenarios, learn the mapping between real operations and simulation, plan tasks, interpret simulation results, and improve strategies. |
| `automation-agent-platform` | Run and coordinate agents, tools, and workflows. Manage runtime, permissions, execution controls, and audit records. |
| `scenario-evaluation` | Compare simulated predictions with real outcomes. Maintain test scenarios, metrics, regression checks, and evaluations of models and agents. |

## Design commitments

- **Reality-to-simulation mapping:** represent the real equipment, processes, constraints, and behaviors that determine each target scenario.
- **Measured model calibration:** validate simulation outputs against real operating data and outcomes; record model versions and supporting evidence.
- **Future scenario testing:** evaluate alternative conditions and plans in simulation before releasing changes to real operations.
- **Evidence-based improvement:** use measured prediction errors and scenario results to update the model and agent.
- **Controlled execution:** route every real-world action through the agent platform's permissions, execution controls, and audit records.

## Implementation sequence

Current projects cover industrial connectors, offline two-machine replay and a read-only Q&A prototype. Simulation, evaluation and the agent platform are planned. See the [Delivery backlog](https://github.com/simulator-bot/design-docs/blob/main/ROADMAP.md).

1. Align event timing, quality and query scope. Keep missing observations unknown.
2. Extract a reusable kernel, retain machining fixtures and verify reuse with MCS, AGV and EAP transfers.
3. Run paired experiments with shared external inputs. Assess reconstruction, predictive error and policy effects separately.
4. Audit advice through the platform. Field actions require separate authorization and validation.
