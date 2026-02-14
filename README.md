# Agent Ontology

A versioned, implementation-first ontology for LLM-powered agent systems.

## Current Version

`v0.1.0`

## Philosophy

This ontology is:

- Practical
- Loggable
- Replayable
- Stack-agnostic
- Evolving

## What v0.1 Covers

Core entities:

- Agent
- Task
- Goal
- Plan
- PlanStep
- Action
- Constraint
- Policy
- Memory
- Artifact (with provenance)
- Observation
- OpenQuestion
- Assumption
- Risk

Execution loop:

Observe -> Orient -> Plan -> Act -> Evaluate -> Store -> Reflect

## Repository Structure

```text
agent-ontology/
  README.md
  schemas/
    agent-ontology-v0.1.json
  CHANGELOG.md
```

## Roadmap

- `v0.2` - Multi-agent coordination primitives
- `v0.3` - Belief and commitment modeling
- `v0.4` - Temporal reasoning layer

