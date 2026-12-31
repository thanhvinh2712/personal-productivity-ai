# Personal Productivity AI Agents

## Overview

This repository contains three reusable AI agents designed to support productivity, personal development, and workplace English learning.

## Agent Catalog

| Agent | Purpose |
|---|---|
| Meeting Notes to Action Items | Extract actionable tasks from meeting notes |
| AI Personal Learning Coach | Generate adaptive learning plans |
| Daily English Learning Agent | Provide personalized workplace English lessons |

## Architecture

Input → Validation → AI Processing → Conditional Logic → Output Validation → Structured Result

## Prerequisites

- GitHub account
- Access to GitHub Copilot Chat
- Permission to access the repository
- An authorized environment for AI usage

## Setup

1. Create or access a GitHub repository.
2. Add the agent configuration files under `.github/agents/`.
3. Open GitHub Copilot Chat.
4. Select the repository as the working context.
5. Select the custom agent if supported, or explicitly reference its instruction file.
6. Provide the required input and execute the pipeline.

## Agent Workflows

### Meeting Notes to Action Items

Read notes → Extract tasks → Validate owners and deadlines → Classify tasks → Generate report.

### AI Personal Learning Coach

Receive learning check-in → Validate assessment score → Select learning mode → Generate learning plan.

### Daily English Learning

Receive learning context → Analyze previous feedback → Select NEW or REVIEW mode → Generate lesson → Validate exercises.

## Conditional Logic

- Missing meeting information: NEEDS_CLARIFICATION.
- Invalid assessment score: NEEDS_INPUT.
- Low learning score: REVIEW mode.
- High learning score: ADVANCE mode.

## Error Handling

- Validate inputs before processing.
- Stop processing when required information is missing or invalid.
- Return an explanatory status and recovery instructions.
- Do not fabricate missing information.
- Review AI-generated outputs before use.

## Troubleshooting

- If an agent is unavailable, explicitly reference its instruction file in Copilot Chat.
- If repository access fails, verify account permissions and repository context.
- If the output is incomplete, request targeted corrections.
- If input validation fails, correct the source data and rerun the workflow.

## Execution Mode

The current implementation uses manually initiated AI workflows. Scheduled automation is not enabled.

## Security

Use synthetic, public, or explicitly authorized data only. Do not upload confidential company information, credentials, or customer data.

## Limitations

AI-generated outputs require human validation. Conditional logic is instruction-based and may not behave deterministically in every execution.
