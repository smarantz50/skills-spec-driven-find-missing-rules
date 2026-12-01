## Why
The 2025 vision rider epic said "work like dental" and "done when UAT is signed off", so rules about who approves a configuration, how much lead time setup needs, who is covered and what happens when a group leaves surfaced only during build, acceptance testing or after go-live, and each one cost rework. This change writes those rules down as checkable requirements before anyone builds the next rider.

## What Changes
- A configuration is approved by a second configuration analyst, never the one who built it.
- A rider starts on the first day of a month at least 30 calendar days after its configuration is approved unless the product owner and underwriting both approve a shorter start.
- Dependents are covered when the group covers them on its medical plan, with that plan's age limit.
- A new hire in a waiting period gets the rider when their medical coverage starts.
- Go-live requires Fabrikam Vision Services to accept a synthetic test eligibility file and the eight standard test claims to pay as expected.
- If a group's coverage ends before go-live, the request is cancelled and Fabrikam Vision Services is told to drop the group.
- For a mid-year start, allowances and frequency limits are not prorated; they start fresh on the rider's effective date.

### Requirement: Independent configuration review and approval
A configuration MUST be reviewed and approved by a second configuration analyst, never by the analyst who built it. (Answer 1)

#### Scenario: A second configuration analyst reviews the configuration
- **GIVEN** a configuration built by an analyst
- **WHEN** a second configuration analyst reviews it
- **THEN** the second configuration analyst approves it

#### Scenario: The builder reviews the configuration
- **GIVEN** a configuration built by an analyst
- **WHEN** the analyst who built it reviews it
- **THEN** that analyst MUST NOT approve it

### Requirement: Dependent coverage
Dependents MUST be covered when the group covers dependents on its medical plan, subject to the same age limit as that plan. (Answer 2)

#### Scenario: The group covers dependents
- **GIVEN** the group covers dependents on its medical plan
- **WHEN** a dependent is within that plan's age limit
- **THEN** the dependent MUST be covered by the rider

#### Scenario: The group does not cover dependents or the age limit is exceeded
- **GIVEN** the group does not cover dependents on its medical plan, or a dependent is beyond that plan's age limit
- **WHEN** rider coverage is determined
- **THEN** the dependent MUST NOT be covered by the rider
