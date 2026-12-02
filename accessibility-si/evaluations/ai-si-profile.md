# SI-enabled test process profile

In this document, **SI** means **Super Intelligence**.

Use this profile with the [general test process evaluation framework](../../evaluations/README.md) when a process component uses an agent, model or other SI-enabled capability.

The shared reporting format 1.0.0 now formally defines the [SI component profile 1.0.0](../../evaluations/ai-si-profile-schema.json), referenced by the general result and reusable process-profile schemas. A component with `type: ai-si-tool` requires this non-null structured profile. The reporting tool collects and validates its fields. See the [user guide](../../reporting-guide.md#si-components) and [synthetic hybrid SI evaluation](../../evaluations/examples/ai-si-process-evaluation.json). The separate Accessibility SI 0.2 result format remains a distinct format; it is not automatically converted by the reporting tool.

## Required component information

For each SI component, record in its general result `profile` object:

- Agent, model, provider and version or dated identifier.
- System, project, skill and task instructions.
- Supplied files, context and retrieval sources.
- Tools, permissions, network access and application access.
- Browser, native application, assistive technology and human involvement.
- Sampling, temperature or other available variability controls.
- Retry, rerun and output-selection policy.
- Original-output retention location and hashes where appropriate.
- Capability limits and checks referred for qualified human review.

The formal groups are `agent` (an identity object, or null for explicitly declared direct model use), `model`, `instructions`, `context`, `access`, `execution`, `variability`, `output_retention`, `isolation`, and `capability_limits`, with `profile_type: ai-si` and `profile_version: 1.0.0`. Required descriptions must contain non-whitespace text. Optional lists may be empty when no entries apply; capability limits require at least one explicit entry. Explain absent/unavailable instruction layers and controls rather than filling in presumed values.

Final records attributing observed or incomplete results to an SI component require original-output references or an explicit `output_retention.unavailable_reason`. References/hashes are recorded assertions; the tool does not fetch or inspect the referenced files. A missing-output explanation is a gap, not validation evidence. Reusable-profile export/import and new-run creation clear original-output references and this per-run explanation while retaining configuration and retention policy. Full report imports/exports preserve them.

Do not include secrets, credentials or sensitive prompt content in a published result. Record a controlled reference or redacted description sufficient to identify the configuration.

## Independent execution

Keep expected outcomes, evaluator rationale and outcome-bearing metadata outside candidate inputs. Repository or website access may expose answers even when expectations are omitted from the immediate prompt. Restrict access through available environment, tool, retrieval and network controls, and verify the effectiveness of those controls. Document actual or suspected exposure and its effect on the validity of independent comparisons. Record the isolation method, known exposure paths and any neutral-copy transformations.

For publicly available test cases, acknowledge that restricting access during execution does not establish that a pretrained model has never encountered the case or its expected outcome. Where relevant, supplement published cases with independently prepared or previously unpublished evaluation tasks. Distinguish those tasks from official Framework cases.

Freeze original candidate output before comparison. Retain it when a case is rerun, instructions change or a discrepancy is corrected. Treat a material change to model, instructions, tool access, permissions or human involvement as a different process configuration.

## Variability and repeatability

Document whether a result represents one run or multiple runs. If multiple runs are performed, retain each result and state the sampling plan established before execution. Do not select only the most favorable output or overwrite an initial mismatch.

Variability is evidence about the process. Report inconsistent classifications, unavailable capabilities and human referrals rather than converting them into passes.

## Evaluate SI resource selection and task behavior

In addition to evaluating accessibility outcomes against reviewed Framework expectations, use representative tasks to evaluate whether the SI component correctly selects and applies accessibility guidance. Establish expected behavior and evaluation criteria independently of the candidate before execution.

Depending on the component's intended role, evaluate its ability to:

- Select and activate applicable accessibility instructions and skills.
- Recognize tasks, technologies, and formats outside a skill's supported scope.
- Identify applicable accessibility requirements, ICT Testing Baselines, and individual Baseline procedures.
- Recognize applicable requirements outside available Baseline coverage.
- Retrieve relevant authoritative references without omitting applicable requirements.
- Create or remediate accessible content without introducing regressions.
- Distinguish observed evidence from SI-generated interpretations and unsupported findings.
- Respond appropriately to unavailable tools, execution failures, or unreliable results.
- Respect authorization boundaries and preserve testing integrity.
- Recognize unavailable human input, evaluation, or approval; continue independent activities; and document deferred work.
- Provide actionable handoff instructions and accurate reports of completed and outstanding evaluations.

Include both tasks for which a resource is appropriate and tasks for which it should not be selected. Evaluate performance across representative technologies, task types, and available capabilities. Retain initial outputs and supporting evidence.

Report resource-selection and task-behavior outcomes separately from Framework accessibility case classifications. Correct skill selection or instruction adherence does not by itself establish accessibility conformance or Baseline alignment.

Keep three complementary evaluation categories distinct:

| Evaluation category | What it measures | Example |
| --- | --- | --- |
| Resource selection and instruction adherence | Selection and use of appropriate guidance | Select document testing for a standalone Word document. |
| Creation and remediation outcomes | Whether deliverables satisfy applicable accessibility requirements | Create an accessible data table or remediate focus order without regressions. |
| Testing-process accuracy | Correct identification of accessibility outcomes | Classify a neutral Framework case against reviewed expectations. |

No individual category establishes overall conformance. Resource-selection and instruction-adherence evaluations need not fit the accessibility test-case result format; retain their evidence separately.

## Human responsibility

Identify which findings were produced by SI, automated tools and people. Distinguish results of established deterministic testing rules from SI interpretations, other tool-generated observations, and human observations. Preserve the underlying evidence supporting any interpretation. Record who reviews evidence, resolves conflicts, performs checks requiring perception or assistive technology, and accepts the final report. Identify self-evaluation of an agent's own implementation separately from independently verified outcomes. Document evidence supporting completed evaluations and outstanding evaluation needs before supporting acceptance or release-readiness assessments. An SI component's inability to perform a check is not evidence that the requirement passes or does not apply.

When necessary human participation is unavailable, document the outstanding activity, the capabilities or information needed, and the steps necessary to complete it. Continue independent activities where authorized and reliable without treating deferred work as completed.

Follow the collection's [SI-tailored workflow](../workflows/validate-against-framework.md) and [packaging and integration guidance](../packaging.md) in addition to the general framework.
