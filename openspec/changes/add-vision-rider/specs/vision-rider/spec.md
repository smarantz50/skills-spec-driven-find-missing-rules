## ADDED Requirements

### Requirement: Setup lead time
A vision rider MUST take effect on the first day of a month at least 30 calendar
days after its configuration is approved, unless the product owner and
underwriting approve an exception.

#### Scenario: Short-notice start needs approval
- **GIVEN** a configuration approved on 2025-06-10
- **WHEN** the group asks to start on 2025-07-01
- **THEN** the setup is held until the product owner and underwriting approve the exception
### Requirement: Independent configuration review
A vision rider configuration MUST be approved by a second configuration analyst, never the analyst who built it.

#### Scenario: Builder cannot approve their own work
- **GIVEN** a configuration built by analyst A
- **WHEN** analyst A tries to approve it
- **THEN** the approval is refused until a different configuration analyst approves it

### Requirement: Go-live readiness
A vision rider MUST NOT go live until Fabrikam Vision Services accepts a synthetic test eligibility file and the eight standard test claims pay as expected.

#### Scenario: Fabrikam rejects the test file
- **GIVEN** a configured rider with all eight standard test claims paying as expected
- **WHEN** Fabrikam Vision Services rejects the synthetic test eligibility file
- **THEN** the rider does not go live

### Requirement: Group leaves before go-live
When a group's coverage ends before its vision rider goes live, the request MUST be cancelled and Fabrikam Vision Services MUST be told to drop the group.

#### Scenario: Group's coverage ends before go-live
- **GIVEN** a rider request for a group that has not yet gone live
- **WHEN** the group's coverage ends
- **THEN** the request is cancelled and Fabrikam Vision Services is told to drop the group

### Requirement: Partner file layout
The vision rider plan MUST specify the partner's file layout. (Gap comparison row 2: Partner's file layout; move: Plan)

#### Scenario: Plan specifies the partner's file layout
- **GIVEN** a plan for the vision rider
- **WHEN** the plan is prepared
- **THEN** the plan MUST specify the partner's file layout

#### Scenario: Plan omits the partner's file layout
- **GIVEN** a plan for the vision rider
- **WHEN** the plan does not specify the partner's file layout
- **THEN** the plan MUST specify the partner's file layout
