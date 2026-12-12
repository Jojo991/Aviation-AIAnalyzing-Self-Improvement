<img width="990" height="150" alt="Microsoft Agent-a-thon_banner_WEB_990x150" src="https://github.com/user-attachments/assets/5f550061-077d-421c-bba2-4a5820e72fad" />

# Aviation AI: Analyzing Self-Improvement

A two-agent prototype that flags unusual aircraft sensor readings and summarizes the evidence for qualified engineers. It supports triage; it does not diagnose faults or make maintenance decisions.

## Problem
An unusual sensor reading may warrant review, but a single reading may not provide enough evidence to explain what happened. The challenge is to flag the issue without overstating what the data supports.

## Approach
1. **Screening agent:** Reviews the input and flags readings that warrant attention.
2. **Evidence review agent:** Summarizes available evidence, identifies what is missing, and routes the case for engineer review.

## Demo and finding
In the synthetic **10.0-bar** demo case, the prototype flagged the reading for engineer review without making an unsupported diagnosis or recommending maintenance. The reading belongs to a synthetic scenario; it is not a general aviation threshold. This demo illustrates the workflow, not operational readiness.

## Next step: Controlled self-improvement
Test whether an agent can propose a clearer instruction without weakening its safeguards. Keep the original instructions unchanged and review any proposed change before applying it.
