# Assumption Tracker: {{project_name}}

> **File Location**: `/docs/prd/brief-assumptions.md`
> **Last Updated**: {{last_updated_date}}
> **Total Assumptions**: {{total_assumptions}} | **Validated**: {{validated_count}} | **Pending**: {{pending_count}}

---

## Assumption Summary Dashboard

<summary_dashboard>

| Category | Total | High Risk | Medium Risk | Low Risk | Validated | Pending |
|----------|-------|-----------|-------------|----------|-----------|----------|
| {{category}} | {{total}} | {{high}} | {{medium}} | {{low}} | {{validated}} | {{pending}} |

<instructions>
One row each: Problem, Users, Solution, Market, Business.
</instructions>
</summary_dashboard>

---

<instructions>
Repeat the section below for Problem, User, Solution, Market, and Business.
</instructions>

## {{category}} Assumptions

### High Impact Assumptions

{{#each high_impact_assumptions}}

#### {{id}}. {{assumption_statement}}

- Impact: HIGH | Confidence: {{confidence_level}}% | Status: {{validation_status}}
- Rationale: {{rationale}}
- Evidence: {{evidence_description}}
- Validation Method: {{validation_method}}
- Validation Timeline: {{validation_deadline}}
- Owner: {{assumption_owner}}
- Last Updated: {{last_updated}}

Risk if False: {{risk_if_false}}
Validation Plan: {{validation_plan}}
Success Criteria: {{success_criteria}}
{{/each}}

### Medium Impact Assumptions

{{#each medium_impact_assumptions}}

#### {{id}}. {{assumption_statement}}

- Impact: MEDIUM | Confidence: {{confidence_level}}% | Status: {{validation_status}}
- Evidence: {{evidence_description}}
- Validation Method: {{validation_method}}
- Owner: {{assumption_owner}}
{{/each}}

### Low Impact Assumptions

{{#each low_impact_assumptions}}

#### {{id}}. {{assumption_statement}}

- Impact: LOW | Confidence: {{confidence_level}}% | Status: {{validation_status}}
- Evidence: {{evidence_description}}
{{/each}}

---

## Validation Pipeline

<validation_pipeline>

### High Priority (Immediate Validation Required)

{{#each high_priority_validations}}

- {{assumption_id}}: {{assumption_statement}}
  - Method: {{validation_method}}
  - Timeline: {{validation_deadline}}
  - Owner: {{assumption_owner}}
  - Status: {{validation_status}}
{{/each}}

### Medium Priority (Planned Validation)

{{#each medium_priority_validations}}

- {{assumption_id}}: {{assumption_statement}}
  - Method: {{validation_method}}
  - Timeline: {{validation_deadline}}
  - Owner: {{assumption_owner}}
  - Status: {{validation_status}}
{{/each}}

### Low Priority (Monitor Only)

{{#each low_priority_validations}}

- {{assumption_id}}: {{assumption_statement}}
  - Method: {{validation_method}}
  - Status: {{validation_status}}
{{/each}}
</validation_pipeline>

## Validation Results Log

### Recently Validated Assumptions

{{#each recent_validations}}

#### {{assumption_id}}. {{assumption_statement}}

- **Validation Date**: {{validation_date}}
- **Method Used**: {{validation_method}}
- **Result**: {{validation_result}}
- **Confidence Level**: {{new_confidence_level}}%
- **Evidence**: {{validation_evidence}}
- **Impact on Project Brief**: {{brief_impact}}

**Key Findings**: {{key_findings}}
**Action Items**: {{action_items}}
{{/each}}

### Validation Failures/Challenges

{{#each validation_failures}}

#### {{assumption_id}}. {{assumption_statement}}

- **Validation Date**: {{validation_date}}
- **Method Used**: {{validation_method}}
- **Issue**: {{validation_issue}}
- **Next Steps**: {{next_steps}}
- **Revised Timeline**: {{revised_timeline}}
{{/each}}

## Assumption Risk Analysis

### High Risk Assumptions (Impact: HIGH, Confidence: <70%)

{{#each high_risk_assumptions}}

- **{{assumption_id}}**: {{assumption_statement}}
- **Current Confidence**: {{confidence_level}}%
- **Risk Level**: {{risk_level}}
- **Mitigation Plan**: {{mitigation_plan}}
{{/each}}

### Assumptions Requiring Immediate Attention

{{#each immediate_attention_assumptions}}

- **{{assumption_id}}**: {{assumption_statement}}
- **Issue**: {{attention_reason}}
- **Deadline**: {{attention_deadline}}
- **Owner**: {{assumption_owner}}
{{/each}}

## Evidence Quality Assessment

### Strong Evidence (Confidence 80-100%)

{{#each strong_evidence_assumptions}}

- **{{assumption_id}}**: {{assumption_statement}}
- **Evidence Type**: {{evidence_type}}
- **Source**: {{evidence_source}}
- **Confidence**: {{confidence_level}}%
{{/each}}

### Moderate Evidence (Confidence 60-79%)

{{#each moderate_evidence_assumptions}}

- **{{assumption_id}}**: {{assumption_statement}}
- **Evidence Type**: {{evidence_type}}
- **Source**: {{evidence_source}}
- **Confidence**: {{confidence_level}}%
- **Improvement Needed**: {{improvement_plan}}
{{/each}}

### Weak Evidence (Confidence <60%)

{{#each weak_evidence_assumptions}}

- **{{assumption_id}}**: {{assumption_statement}}
- **Evidence Type**: {{evidence_type}}
- **Source**: {{evidence_source}}
- **Confidence**: {{confidence_level}}%
- **Validation Priority**: HIGH
- **Validation Plan**: {{validation_plan}}
{{/each}}

## Next Steps and Action Items

<action_items>

### Immediate Actions (This Week)

{{#each immediate_actions}}

- {{action_item}}
  - Owner: {{action_owner}}
  - Due Date: {{due_date}}
  - Related Assumptions: {{related_assumptions}}
{{/each}}

### Short-term Actions (Next 2 Weeks)

{{#each short_term_actions}}

- {{action_item}}
  - Owner: {{action_owner}}
  - Due Date: {{due_date}}
  - Related Assumptions: {{related_assumptions}}
{{/each}}

### Long-term Actions (Next Month)

{{#each long_term_actions}}

- {{action_item}}
  - Owner: {{action_owner}}
  - Due Date: {{due_date}}
  - Related Assumptions: {{related_assumptions}}
{{/each}}
</action_items>

<instructions>
- Risk level High: impact HIGH and confidence <70%.
- Status: VALIDATED, IN_PROGRESS, PLANNED, DEFERRED, FAILED (assumption false, update the project brief).
- Evidence Type: PRIMARY, SECONDARY, QUANTIFIED, QUALITATIVE.
</instructions>
