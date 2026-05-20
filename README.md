# Promptfoo LLM Red-Teaming Suite

A programmatic diagnostic testing framework built to systematically execute adversarial security testing, vulnerability scanning, and prompt-injection hardening on Large Language Models.

## Overview
This tool automates adversarial attack simulations against conversational and agentic AI architectures. By running validation tests against custom output assertions, it isolates vulnerabilities such as unauthorized system overrides, credential exfiltration, and downstream data leaks.

## Capabilities
- **Adversarial Simulation:** Batches structured payloads across multiple attack vectors.
- **Automated Assertion Rules:** Checks LLM outputs programmatically for defensive adherence.
- **Security Scorecarding:** Computes an immediate, clear safety baseline metric.

## Setup
```bash
npm install