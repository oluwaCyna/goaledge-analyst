# GoalEdge Analyst
## Project Instructions, Architecture and Development Roadmap

**Project:** GoalEdge Analyst  
**Application type:** Independent Football Research and Betting Analysis Agent  
**Current milestone:** Milestone 1 — Football Research Collector  
**Current status:** Foundation development  
**Primary language:** Python  
**Development environment:** Windows, VS Code  
**Integration target:** GoalEdge Laravel application

---

# 1. Project Overview

GoalEdge Analyst is an independent football research application that will eventually become an autonomous AI-powered football betting analyst.

Its purpose is to independently discover football fixtures, research relevant information, analyse available data and identify potential betting opportunities.

The application should be capable of researching:

- Upcoming football fixtures.
- Historical team and competition statistics.
- Goals scored and conceded.
- Expected goals (xG) and expected goals against (xGA).
- Home and away performance.
- Team form and consistency.
- Bookmaker odds and market movements.
- Injuries and suspensions.
- Confirmed and probable lineups.
- Tactical information.
- Referee statistics.
- Competition importance and team motivation.
- Other relevant football information.

The long-term objective is to build an intelligent analyst that can independently determine what information it needs, retrieve that information, evaluate its reliability, perform statistical analysis and produce evidence-based betting recommendations.

The system must never place bets automatically. All betting decisions and transactions remain under the user's control.

## Core Philosophy

The application must prioritise:

1. Data accuracy.
2. Source reliability.
3. Transparency.
4. Independent research.
5. Statistical evidence.
6. Reproducibility.
7. Maintainability.
8. Cost efficiency.

Never fabricate football information, statistics, odds, sources or predictions.

When information cannot be retrieved or verified, explicitly report that it is unavailable.

Do not force a prediction when the available evidence is insufficient.

---

# 2. Important Architectural Decisions

These decisions should guide every implementation.

## 2.1 The Analyst Is the Primary Researcher

The Python application is responsible for independently obtaining football information.

It should not depend on the Laravel application to perform all research.

The analyst will eventually:

1. Discover upcoming fixtures.
2. Determine what information is required.
3. Select appropriate research sources.
4. Retrieve information.
5. Extract and normalize the information.
6. Evaluate source reliability.
7. Identify missing or conflicting information.
8. Perform statistical analysis.
9. Generate predictions when sufficient evidence exists.
10. Submit structured research and predictions to GoalEdge.

## 2.2 GoalEdge Laravel Is the Persistent Data Platform

The existing GoalEdge Laravel application will eventually be expanded or replaced with a new version.

Its responsibilities will primarily include:

- Persistent storage.
- Historical research records.
- Prediction records.
- Prediction version history.
- Results and settlement records.
- Performance analytics.
- Dashboard and visualisation.
- API endpoints for communication with the analyst.
- Authentication and data validation.

The Python analyst should eventually communicate with Laravel through a private API.

Do not introduce direct database access from the Python application unless there is a compelling architectural reason.

## 2.3 Multiple Independent Data Sources

Do not assume one website provides all the information required.

Different sources may be needed for:

- Fixtures.
- Historical results.
- Team statistics.
- xG information.
- Bookmaker odds.
- Injuries.
- Lineups.
- Referee information.
- News and tactical information.

Each source must have its own adapter.

The core application must remain independent of individual websites.

## 2.4 Cost Restrictions

The project should initially rely on:

- Publicly accessible websites.
- Free public datasets.
- Free APIs where available.
- Permitted browser-based research.
- Publicly accessible historical information.

Do not make paid football data APIs a requirement.

AI model API costs are a separate consideration and will be evaluated when we reach the AI milestone.

Respect website terms, licensing, robots directives, rate limits and access restrictions.

Do not bypass authentication, paywalls, CAPTCHAs or anti-bot protections.

## 2.5 AI Integration Comes Later

Do not introduce an AI model during Milestone 1.

The initial application must establish reliable data retrieval, extraction, validation and storage.

The future AI agent should use deterministic Python functions for calculations wherever possible.

AI should handle contextual research, reasoning, tool selection and explanations rather than unnecessarily replacing ordinary application logic.

---

# 3. Preferred Football Competitions

The analyst should eventually scan all competitions for which reliable information is available.

However, the following eight competitions are our initial priorities:

| Priority | Competition |
|---|---|
| 1 | English Premier League |
| 2 | Spanish La Liga |
| 3 | Italian Serie A |
| 4 | German Bundesliga |
| 5 | French Ligue 1 |
| 6 | Eredivisie |
| 7 | English Championship |
| 8 | Portuguese Primeira Liga |

Other competitions should not be excluded simply because they are less popular.

Competition coverage should eventually be classified:

- Tier 1: Priority competitions.
- Tier 2: Other competitions with reliable data.
- Tier 3: Competitions with insufficient or unreliable information.

The analyst should learn which competitions and markets produce the most reliable results through historical evaluation.

---

# 4. Technology Stack

## Current technology

| Technology | Responsibility |
|---|---|
| Python | Main application language |
| Requests | HTTP requests |
| BeautifulSoup | HTML parsing |
| Playwright | Browser automation for JavaScript-rendered pages |
| Pydantic | Data models and validation |
| Pytest | Automated testing |
| python-dotenv | Environment configuration |
| Logging | Application logs |

## Future technology

Potential additions include:

- NumPy and SciPy for statistical calculations.
- AI model provider integrations.
- PostgreSQL or MySQL connectivity through Laravel APIs.
- Scheduling and background execution.
- Additional browser and research tools.

Do not install unnecessary dependencies before they are needed.

Do not introduce large agent frameworks without a clear architectural justification.

---

# 5. Development Roadmap

The application will be developed in seven milestones.

Do not skip milestones or implement future functionality prematurely.

## Milestone 1 — Football Research Collector

**Status: IN PROGRESS**

Objective:

Build the foundation for collecting football information from independent sources.

Requirements:

1. Create a modular project structure.
2. Implement a source adapter interface.
3. Implement HTTP retrieval utilities.
4. Implement browser-based retrieval utilities.
5. Create Pydantic data models.
6. Support fixture extraction.
7. Preserve source attribution.
8. Validate extracted information.
9. Detect duplicate fixtures.
10. Save normalized records as JSON.
11. Preserve raw source responses separately.
12. Implement logging.
13. Implement meaningful error handling.
14. Write unit tests.
15. Support environment-based configuration.

The initial collector should retrieve:

- Competition.
- Home team.
- Away team.
- Kickoff date and time.
- Source URL.
- Retrieval timestamp.

The first source must be evaluated before implementation.

Do not assume that every public website permits automated access.

Do not hardcode source-specific extraction logic into the core application.

**Completion criteria:**

- At least one permitted source adapter works.
- Fixtures can be retrieved successfully.
- Records are normalized and validated.
- Duplicate detection works.
- Raw and normalized data are stored separately.
- Source attribution is preserved.
- Automated tests pass.
- Extraction failures are reported clearly.

## Milestone 2 — Multi-Source Discovery and Research

**Status: NOT STARTED**

Objective:

Expand the collector to discover and retrieve fixtures across priority competitions and other accessible leagues.

Requirements:

- Integrate multiple independent sources.
- Discover upcoming fixtures.
- Identify competition coverage.
- Normalize team and competition identities.
- Detect duplicate fixtures across sources.
- Resolve conflicting fixture information.
- Track source reliability.
- Identify missing coverage.
- Maintain source-specific retrieval strategies.
- Report incomplete research.

The analyst should collect as much reliable information as available resources permit.

Do not impose an arbitrary maximum number of matches.

If a fixture cannot be researched adequately, mark it as incomplete rather than inventing missing information.

## Milestone 3 — Historical Statistics, Odds and Contextual Information

**Status: NOT STARTED**

Objective:

Collect the information needed for meaningful football analysis.

Research categories:

### Historical statistics
- Current-season performance.
- Last five matches.
- Home and away performance.
- Goals scored.
- Goals conceded.
- Clean sheets.
- Scoring consistency.
- Conceding consistency.
- Over/under statistics.
- BTTS statistics.
- xG and xGA where reliable.

### Betting odds
- Straight win.
- Over 1.5.
- Over 2.5.
- Over 3.5.
- Under 2.5.
- Under 3.5.
- BTTS Yes/No.

SportyBet Nigeria is the primary bookmaker of interest.

Record the actual bookmaker, market, price, source and retrieval timestamp.

Never invent odds.

If SportyBet information is unavailable, explicitly report that it could not be retrieved.

### Team and match context
- Injuries.
- Suspensions.
- Confirmed lineups.
- Probable lineups.
- Tactical information.
- Referee statistics.
- Rest days.
- Fixture congestion.
- Competition importance.
- Team motivation.
- Relevant news.

Keep historical information distinct from current information.

Record source attribution and retrieval timestamps.

## Milestone 4 — Autonomous AI Agent

**Status: NOT STARTED**

Objective:

Introduce an AI-powered agent capable of independently conducting football research.

The agent should be able to:

1. Receive a research assignment.
2. Determine what information is required.
3. Plan research activities.
4. Select appropriate tools.
5. Retrieve information.
6. Evaluate findings.
7. Identify missing information.
8. Conduct additional research.
9. Decide when sufficient evidence exists.
10. Produce a structured research report.

The architecture should separate:

- AI model provider.
- Agent orchestrator.
- Research tools.
- Source adapters.
- Data extraction.
- Statistical functions.
- GoalEdge integration.

Support the possibility of switching between hosted and local AI models without rewriting the research system.

Implement limits for:

- Research duration.
- Tool calls.
- API expenditure.
- Retries.
- Maximum research depth.

The agent must distinguish verified facts, assumptions and unavailable information.

## Milestone 5 — Statistical Prediction Engine

**Status: NOT STARTED**

Objective:

Develop a transparent statistical engine that evaluates football betting markets.

Initial modelling approach:

- Expected goals estimation.
- Team attacking strength.
- Team defensive strength.
- Home advantage.
- Away performance.
- Poisson scoreline probabilities.
- Market probability calculations.
- Bookmaker implied probabilities.
- Margin removal.
- Fair odds.
- Expected value.
- Edge calculations.

Initial markets:

- Straight Win (1X2).
- Over 1.5.
- Over 2.5.
- Over 3.5.
- Under 2.5.
- Under 3.5.
- BTTS Yes.
- BTTS No.

Evaluate every market independently.

Distinguish between:

- High-probability selections.
- Positive expected-value selections.
- Selections that satisfy both.
- Selections that should be rejected.

Do not force selections.

Accumulators must account for correlation between selections. Do not blindly multiply probabilities.

Backtesting must use historical information without data leakage.

Evaluate:

- Accuracy.
- ROI.
- Calibration.
- Closing-line value.
- Drawdown.
- Performance by competition.
- Performance by market.
- Model version performance.

Model improvements must be evidence-based and documented.

## Milestone 6 — GoalEdge Laravel Integration

**Status: NOT STARTED**

Objective:

Connect the Python analyst to the GoalEdge Laravel application.

The analyst should be able to:

- Retrieve historical research.
- Retrieve previous predictions.
- Submit new research.
- Submit prediction candidates.
- Submit prediction revisions.
- Submit source observations.
- Submit match results.
- Retrieve performance information.

Laravel should validate incoming records and maintain persistent historical records.

Important requirements:

- API authentication.
- Input validation.
- Duplicate prevention.
- Idempotency.
- Audit logs.
- Immutable prediction history.
- Versioned predictions.
- Source attribution.
- Error handling.

Laravel remains the source of truth for recorded predictions and historical performance.

A revised prediction must never silently overwrite an earlier prediction.

## Milestone 7 — Scheduling, Monitoring and Autonomous Operations

**Status: NOT STARTED**

Objective:

Make the analyst capable of operating independently on a recurring schedule.

Planned operations:

- Daily fixture discovery.
- Daily research.
- Weekend comprehensive research.
- Match-specific on-demand analysis.
- Prediction monitoring.
- Match result verification.
- Prediction settlement.
- Performance reporting.

The system should support:

- Scheduled tasks.
- Background execution.
- Retry handling.
- Failure notifications.
- Execution logs.
- Research status monitoring.
- Data quality monitoring.
- Resource usage monitoring.

Initially, the application will run locally on Windows.

The computer must remain powered on and connected to the internet for scheduled local operations.

A VPS deployment can be considered later.

---

# 6. Coding Standards and Development Rules

Copilot must follow these rules throughout development.

## Architecture

- Prefer modular, loosely coupled components.
- Keep source-specific code inside source adapters.
- Keep business logic separate from data retrieval.
- Avoid unnecessary abstractions.
- Avoid monolithic files.
- Use meaningful names.
- Use type hints where appropriate.
- Document non-obvious decisions.
- Follow Python conventions.

## Data integrity

- Never fabricate data.
- Never silently discard extraction errors.
- Preserve original source information.
- Preserve retrieval timestamps.
- Keep raw responses separate from normalized records.
- Validate incoming data.
- Detect duplicates.
- Report conflicting information.
- Distinguish unavailable information from zero or false values.

## Configuration

- Use environment variables for configuration.
- Keep secrets out of source control.
- Provide `.env.example`.
- Do not hardcode API keys, passwords or sensitive configuration.

## Testing

- Write tests for important functionality.
- Test validation failures.
- Test duplicate detection.
- Test error handling.
- Use fixtures and mocked HTTP responses where appropriate.
- Avoid depending on live websites for ordinary unit tests.
- Run relevant tests after implementation.

## Dependencies

- Add dependencies only when required.
- Explain why a new dependency is necessary.
- Avoid introducing unnecessary frameworks.

## Implementation approach

Work incrementally.

Before implementing a component:

1. Explain its purpose.
2. Explain where it belongs.
3. Explain its responsibilities.
4. Identify important design decisions.

After implementation:

1. Explain what was created.
2. Explain how the components work together.
3. Identify files changed.
4. Explain how to run or test the functionality.
5. Report any outstanding limitations.

Do not generate the entire application in one response.

Do not skip explanations simply because Copilot can generate the code.

The developer is learning Python and wants to understand the architecture and implementation.

---

# 7. Mandatory Project Progress Tracking

This document is the permanent project reference.

Copilot must keep it updated as the project evolves.

Whenever a meaningful implementation task is completed, update the relevant progress information in this file.

## Current Progress

| Milestone | Status |
|---|---|
| 1. Football Research Collector | IN PROGRESS |
| 2. Multi-Source Discovery | NOT STARTED |
| 3. Statistics, Odds and Context | NOT STARTED |
| 4. Autonomous AI Agent | NOT STARTED |
| 5. Statistical Prediction Engine | NOT STARTED |
| 6. GoalEdge Laravel Integration | NOT STARTED |
| 7. Scheduling and Autonomous Operations | NOT STARTED |

### Milestone 1 Task Tracker

| Task | Status |
|---|---|
| Project structure | COMPLETED |
| Environment configuration | IN PROGRESS |
| Logging | PENDING |
| Pydantic schemas | PENDING |
| Source adapter interface | PENDING |
| HTTP retrieval utility | PENDING |
| Browser retrieval utility | PENDING |
| First source investigation | PENDING |
| First fixture adapter | PENDING |
| Fixture validation | PENDING |
| Duplicate detection | PENDING |
| Raw response storage | PENDING |
| Normalized JSON storage | PENDING |
| Unit tests | PENDING |

Update these statuses as tasks are completed.

Use only:

- NOT STARTED
- PENDING
- IN PROGRESS
- COMPLETED
- BLOCKED
- DEFERRED

Do not mark a task completed unless the implementation exists and has been verified.

## Progress Update Rules

Whenever a milestone or meaningful development task is completed:

1. Update the current milestone.
2. Update the milestone status.
3. Update the task tracker.
4. Record important implementation decisions.
5. Record newly introduced dependencies.
6. Record outstanding issues.
7. Record relevant test results.
8. Update the next recommended development task.

Do not remove historical decisions merely because the implementation changes.

If a previous architectural decision is replaced, document the new decision and why it changed.

Do not mark an entire milestone completed merely because its basic structure exists. Its completion criteria must be satisfied.

Before moving to another milestone, explicitly verify that the current milestone's completion criteria have been met.

---

# 8. Decision Log

Maintain a record of important technical decisions here.

| Date | Decision | Reason |
|---|---|---|
| Initial | Python selected for the analyst | Strong ecosystem for research, data extraction and AI integration |
| Initial | Laravel remains the persistent data platform | Separates autonomous research from storage and dashboard responsibilities |
| Initial | Multiple independent source adapters | Avoids dependence on one football data provider |
| Initial | No paid football data API requirement | Project must remain cost-conscious |
| Initial | AI integration postponed until Milestone 4 | Establish reliable data collection first |
| Initial | Local Windows execution initially | Simplifies development and avoids initial hosting costs |
| 2026-12-23 | Source packages use a `src/` layout | Separates importable application code from tests and repository tooling |

Add new decisions as the project evolves.

---

# 9. Change Log

Maintain a short record of meaningful development progress.

Format:

```text
## YYYY-MM-DD

Milestone:
Completed:
Files created or modified:
Dependencies added:
Tests:
Outstanding issues:
Next task:
```

Do not record every minor code edit. Record meaningful progress.

## 2026-12-23

Milestone:
1. Football Research Collector

Completed:
- Created a minimal Python `src/` package structure.
- Added a reproducible `pyproject.toml` dependency manifest and Pytest configuration.
- Added `.env.example` for non-secret environment settings.
- Added `.gitignore` to exclude the virtual environment, cache files and local `.env`.
- Added an initial package import test.

Dependencies added:
- No new packages were installed. The manifest declares the project libraries already identified in the current environment: Requests, BeautifulSoup, Playwright, Pydantic, Pytest and python-dotenv.

Tests:
- `C:\python\goaledge-analyst\.venv\Scripts\python.exe -m pytest`
- Result: `1 passed`

Outstanding issues:
- Environment loading and application logging are not implemented.
- The source adapter, HTTP/browser utilities and fixture pipeline are not implemented.
- No first-source access investigation has been performed.

Next task:
- Implement environment-based configuration loading, or if that is deferred, begin the first permitted-source investigation.

---

# 10. Instructions for GitHub Copilot

Treat this document as the primary project specification.

Before implementing a task:

1. Read the relevant milestone.
2. Check the current progress tracker.
3. Review the architectural requirements.
4. Check the decision log.
5. Understand existing code before modifying it.

When implementing:

- Work only on the requested task.
- Do not prematurely implement future milestones.
- Do not rewrite working components without a clear reason.
- Do not introduce unnecessary complexity.
- Do not assume external websites permit automated access.
- Do not invent data or API endpoints.
- Do not silently change architectural decisions.

After implementation:

- Explain the changes.
- Run relevant tests.
- Identify unfinished work.
- Update this document's progress tracker.
- Add a change-log entry when meaningful progress has been made.

If a task cannot be completed, explain why and leave its status as BLOCKED or PENDING.

If a requirement is ambiguous, ask for clarification rather than making a consequential architectural assumption.

**The goal is not simply to generate code. The goal is to build a reliable, understandable and maintainable football research system incrementally.**