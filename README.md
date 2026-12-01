# ai-customer-success-agent
AI-powered Customer Success workflow with knowledge grounding, automated ticket classification, human-in-the-loop escalation and performance evaluation.
# AI Customer Success Operations Agent
## Workflow Architecture

![n8n Workflow](screenshots/workflow.png)

## Evaluation Results

![KPI Dashboard](screenshots/kpi_dashboard.png)

An AI-powered Customer Success automation workflow combining LLM reasoning, internal knowledge grounding, deterministic business rules, human oversight and performance evaluation.

## Project Overview

Customer Success teams spend significant time handling repetitive support requests, classifying tickets, searching internal documentation and drafting responses.

This project explores how AI can redesign these operational workflows while maintaining quality, reliability and human control.

The prototype automatically processes customer support tickets, identifies customer intent, generates knowledge-grounded responses and routes sensitive or uncertain cases to human specialists.

## Key Features

- Automated customer intent detection
- Ticket classification and priority assignment
- Internal Knowledge Base integration
- AI-generated response drafts
- Structured JSON output validation
- Confidence-based escalation
- Deterministic business rules
- Human-in-the-loop workflow design
- Automated batch processing
- Source data protection
- Performance measurement and LLM evaluation

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Anthropic Claude | LLM reasoning and response generation |
| Google Sheets | Database and Knowledge Base |
| JavaScript | Validation, business logic and data transformation |

## Workflow Architecture

The workflow follows a structured processing pipeline:

1. Retrieve customer support tickets.
2. Process tickets individually through a batch loop.
3. Retrieve internal Knowledge Base articles.
4. Build structured context for the LLM.
5. Generate classifications and suggested responses.
6. Validate the AI-generated output.
7. Apply deterministic escalation rules.
8. Measure processing time.
9. Route tickets to the appropriate human review path.
10. Update the database without modifying original customer messages.

## AI Safety and Guardrails

The system combines probabilistic AI reasoning with deterministic business logic.

Tickets are escalated when:

- AI confidence falls below an experimental threshold of 0.75.
- Structured output validation fails.
- A knowledge gap is detected.
- A request is classified into a sensitive category.
- Ticket priority is high or urgent.
- The LLM recommends human intervention.

All generated responses are drafts. No customer-facing messages are automatically sent.

## Evaluation Framework

A dataset of 12 fictional customer support tickets was designed to evaluate the workflow against predefined expected outcomes.

The evaluation framework measures:

- Classification accuracy
- Escalation accuracy
- Escalation recall and precision
- Knowledge grounding
- Response quality
- Validation pass rate
- AI processing time

Final evaluation results will be documented following completion of the test cases.

## Engineering Challenges and Lessons Learned

During batch testing, a database mapping issue caused original customer messages to be overwritten.

The issue was addressed by removing source data fields from the database update operations and implementing additional validation safeguards.

This reinforced the importance of separating immutable source data from AI-generated outputs.

## Business Value

The proposed solution aims to:

- Reduce repetitive manual support activities.
- Improve consistency across customer interactions.
- Accelerate access to internal knowledge.
- Reduce the risk of missed sensitive requests.
- Enable Customer Success specialists to focus on complex cases.

Actual operational time savings require further measurement against a manual handling baseline.

## Future Improvements

- Salesforce or CRM integration
- Event-driven workflow execution
- Selective retrieval and RAG architecture
- Automated regression testing
- Empirical confidence calibration
- Integrated human approval interface
- Token consumption and API cost monitoring
- Production-grade observability

## Project Status

Functional proof of concept using fictional customer data and simulated internal policies.

This is an independent portfolio project and is not affiliated with any healthcare platform or organisation.
