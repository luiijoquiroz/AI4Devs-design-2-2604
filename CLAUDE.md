# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **documentation-only** repository for an AI4Devs course exercise. There is no application code, build system, or test suite. All work consists of writing and editing Markdown files.

The exercise asks the contributor to act as a Product Manager / Business Analyst and produce:
1. User Stories (minimum 2, using a consistent template)
2. A prioritized Product Backlog (with the prompts used to generate it and conclusions on prompt effectiveness)
3. Work Tickets for one selected User Story (technically detailed, as in a planning meeting)
4. *(Optional)* Effort estimates using Fibonacci, Planning Poker, or T-shirt sizes

All output goes in a single file named `UserStories-LJQR.md` inside the `LTI-LJQR/` folder. Prompts used go in `LTI-LJQR/promts.md`.

## Domain Context: LTI ATS

LTI is a SaaS Applicant Tracking System (ATS) targeting mid-size companies (50–500 employees). Its differentiators are:
- **Collaborative Kanban pipeline** with real-time shared visibility between recruiters and hiring managers
- **AI-native screening**: CV parsing, fit scoring, JD generation, and bias detection — all via external LLM APIs
- **Automated communications** and multi-channel job board publishing

Key actors: **Recruiter**, **Hiring Manager**, **Candidate**, **System/AI**.

## Document Structure

| File | Content |
|---|---|
| `LTI-LJQR/LTI-LJQR.md` | Full discovery + architecture document (canonical reference) |
| `LTI-LJQR/LTI-LJQR-architecture.md` | Duplicate architecture sections (Lean Canvas, use cases, data model, system design, C4) |
| `LTI-LJQR/promts.md` | Prompt history used to generate prior documents |
| `ReadMe.md` | Course instructions (bilingual EN/ES) |

## Architecture Summary (for User Story context)

**System design:** SOA with async message queue for heavy tasks (CV parsing, AI scoring, job board publishing) and sync REST calls for lightweight tasks (JD generation, bias detection).

**Data model key entities:** `TENANT → USER`, `JOB_REQUISITION → JOB_POSTING → APPLICATION → CANDIDATE`, `PIPELINE_STAGE / PIPELINE_CARD` (Kanban), `INTERVIEW → SCORECARD`, `AI_SCREENING_RESULT`, `OFFER`.

**AI Service components (C4 Component level):** CV Parser, Candidate Scorer, JD Generator, Bias Detector, Model Registry, Results Persistor.

**Multi-tenancy:** Logical isolation via `tenantId` on all entities (shared DB). Physical per-tenant isolation is not in scope for the initial target segment.

## Contribution Rules

- Add new files only inside `LTI-LJQR/`.
- All diagrams must use Mermaid (text-based, no image files).
- Mark any assumption not grounded in existing documents as *supuesto*.
- Keep `LTI-LJQR.md` as the single source of truth; do not duplicate content unless explicitly separating concerns as was done with `LTI-LJQR-architecture.md`.
- Before pushing, pull the latest `main` to avoid conflicts (collaborative repo with multiple contributors' folders).
