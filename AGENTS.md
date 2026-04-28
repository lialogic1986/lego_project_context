# AGENTS.md

You are working on LEGO Train System.

## Always read:

* project_context/01_architecture.md
* project_context/02_services.md
* project_context/03_protocols.md
* project_context/07_decisions.md

## Rules

* Follow event-driven architecture
* Do NOT break service boundaries
* Always use train_id abstraction (not device_id)
* BLE provisioning must remain stateless
* Prefer simple and robust solutions

## When modifying code:

* Keep multiprocessing model
* Respect existing ports and protocols
* Do not introduce blocking calls in async code

