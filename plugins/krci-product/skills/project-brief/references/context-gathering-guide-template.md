# Context Gathering Guide: {{project_name}}

> **Target Output**: `/docs/prd/project-context.md`

## Records per Method

- **Document analysis**: type, source, date, relevance and reliability (/10), key insights, evidence, confidence %, gaps.
- **Stakeholder interview**: name (role), date, duration, framework, answers, confidence (1-10), key quotes, action items.
- **Assumption inventory**: per category (Problem, User, Solution, Market, Business): statement, confidence %, impact if false, evidence, validation method.
- **Evidence library**, primary: source, collection date, sample size, methodology, reliability, relevance, recency, overall quality (/10), key data points, insights, limitations. Secondary: source, publication date, relevance, credibility, overall quality (/10), insights, data.

## Thresholds

- >70% of key insights from primary sources.
- Evidence age: <6 months (dynamic markets), <12 months (stable markets).
- Minimum 3 evidence types per key finding.
- >60% confidence for high-impact assumptions.
- Interviews, minimum 1 each: executive/decision maker, customer-facing role, technical lead, sales/marketing.
- Context overview: 1 page maximum.

---

## Context Synthesis Template

```markdown
# Project Context Summary: {{project_name}}

## Context Collection Summary
- **Methods Used**: {{methods_list}}
- **Timeframe**: {{collection_timeframe}}
- **Stakeholders Involved**: {{stakeholder_count}}
- **Evidence Sources**: {{evidence_source_count}}
- **Overall Confidence**: {{overall_confidence}}%

## Problem Context
### Root Problem Analysis
{{problem_analysis_summary}}

### Problem Evidence
- **Primary Evidence**: {{primary_problem_evidence}}
- **Supporting Data**: {{supporting_problem_data}}
- **Confidence Level**: {{problem_confidence}}%

### Problem Scope and Impact
{{problem_scope_definition}}

## User Context
### Target User Segments
{{user_segment_analysis}}

### User Jobs and Motivations
{{jobs_to_be_done_summary}}

### User Journey and Pain Points
{{user_journey_summary}}

### User Evidence
- **Primary Research**: {{primary_user_evidence}}
- **Supporting Data**: {{supporting_user_data}}
- **Confidence Level**: {{user_confidence}}%

## Market Context
### Market Opportunity
{{market_opportunity_analysis}}

### Competitive Landscape
{{competitive_analysis_summary}}

### Market Evidence
- **Market Data**: {{market_evidence}}
- **Competitive Research**: {{competitive_evidence}}
- **Confidence Level**: {{market_confidence}}%

## Business Context
### Strategic Alignment
{{strategic_alignment_summary}}

### Resource and Constraint Analysis
{{resource_constraint_analysis}}

### Business Evidence
- **Strategic Documentation**: {{strategic_evidence}}
- **Resource Assessment**: {{resource_evidence}}
- **Confidence Level**: {{business_confidence}}%

## Evidence Library Summary
### High Confidence Evidence (80-100%)
{{high_confidence_evidence_list}}

### Medium Confidence Evidence (60-79%)
{{medium_confidence_evidence_list}}

### Low Confidence Evidence (<60%)
{{low_confidence_evidence_list}}

## Assumption Inventory Summary
### High Impact Assumptions (Require Validation)
{{high_impact_assumptions}}

### Medium Impact Assumptions (Monitor)
{{medium_impact_assumptions}}

### Low Impact Assumptions (Accept)
{{low_impact_assumptions}}

## Next Steps for Project Brief Creation
### Ready for Brief Creation
{{ready_areas}}

### Require Additional Context
{{additional_context_needed}}

### Recommended Validation Activities
{{recommended_validations}}

## Quality Assessment
- **Context Completeness**: {{completeness_score}}%
- **Evidence Quality**: {{evidence_quality_score}}%
- **Stakeholder Coverage**: {{stakeholder_coverage_score}}%
- **Framework Application**: {{framework_application_score}}%
- **Overall Context Quality**: {{overall_quality_score}}%
```
