---
layout: page
title: CoAnsible
description: Extending Ansible with Concerto's coordination model for adaptive orchestration (Inria, 2024-2026)
img: assets/img/img_1.png
importance: 1
category: research
tags: [Ansible, Concerto, Python, Grid'5000, Orchestration]
links:
  - name: Use-cases repository
    url: https://gitlab.inria.fr/STACK-RESEARCH-GROUP/software/coansible-use-cases
    icon: fa-brands fa-gitlab
  - name: Concerto-D
    url: https://github.com/Concerto-D/concerto-decentralized
    icon: fa-brands fa-github
  - name: STACK team
    url: https://stack-research-group.gitlabpages.inria.fr/web/
    icon: fa-solid fa-flask
  - name: Ansible
    url: https://github.com/ansible/ansible
    icon: fa-brands fa-github
---

From December 2024 to November 2026, as a **Research Engineer at Inria** within the **STACK team**, I developed an **extension for Ansible** that integrates the **coordination mechanisms of Concerto**, a high-level model for orchestrating distributed applications.

On an application spread over five servers, CoAnsible brings deployment time down from **180 s to 70 s** (measured over 30 runs on Grid'5000), by running in parallel what Ansible normally runs in sequence. I also set up its **GitLab CI** pipeline: unit and end-to-end tests, a Docker image published to the registry, and documentation on GitLab Pages.

The objective of this project is to enhance Ansible with **declarative coordination logic**, enabling it to manage complex distributed deployment workflows with native synchronization, event-driven behavior, and inter-component orchestration.

This work is supervised by **Hélène Coullon** and **Baptiste Jonglez**, and takes place within **IMT Atlantique** and **Inria Nantes**, in the context of research on automated infrastructure and edge/cloud software management.

---

### 🧠 Project Goal

- Combine Ansible's widespread usage and simplicity
- With **Concerto's formal coordination model**
- To produce a tool that supports **adaptive and reactive orchestration**

This would enable developers and DevOps engineers to write expressive, **dependency-aware**, and **resilient playbooks** that adapt to real-time system behavior.

---

### 🛠 Technologies Involved

- **Ansible** (automation tool)
- **Concerto DSL** (for coordination)
- **Python & YAML** (for implementation and integration)
- Concepts like **stateful orchestration**, **workflow graphs**, and **runtime control**

---

The project is part of a broader vision within the **STACK team** to improve the automation and reliability of **distributed software deployment** from edge to cloud.
