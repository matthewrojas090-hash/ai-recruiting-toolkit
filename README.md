# AI Recruiting Toolkit

Practical AI workflows for recruiters, recruiting leaders, and Talent Operations teams.

This project applies AI to real recruiting problems without removing human judgment from hiring decisions. The toolkit focuses on clearer intake, stronger personalization, consistent documentation, and more recruiter capacity.

## Why this exists

Recruiters spend significant time turning unstructured conversations and notes into usable information. AI can accelerate that work, but the recruiter must still validate the output, protect candidate information, and own the final decision.

This toolkit is informed by 15+ years of recruiting experience and leadership across technical hiring, infrastructure, cloud, software, data centers, and semiconductor talent.

## Included workflows

| Workflow | Recruiting problem | Output |
|---|---|---|
| [AI Candidate Feedback Drafting Kit](prompts/candidate-feedback-drafting-kit.md) | Approved interview feedback needs to be specific and useful | Shareability check, candidate-facing draft, and recruiter review checklist |
| [AI Search Criteria Change Tracker](prompts/search-criteria-change-tracker.md) | Search requirements change after recruiting starts | Change register, approval queue, and recruiting-material update checklist |
| [AI Offer Handoff Brief](prompts/offer-handoff-brief.md) | Recruiters need to verify approvals before an offer conversation | Approval checklist, unresolved dependencies, and a human-reviewed handoff brief |
| [AI Interview Schedule Recovery Planner](prompts/interview-schedule-recovery-planner.md) | A disrupted interview needs a replacement without losing required coverage | Recovery options, confirmation checklist, and recruiter-reviewed candidate note |
| [AI Candidate Update and Commitment Planner](prompts/candidate-update-commitment-planner.md) | Candidate updates and communication promises need reliable follow-through | Commitment register, internal action plan, and recruiter-reviewed update drafts |
| [AI Sourcing Experiment Planner](prompts/sourcing-experiment-planner.md) | Sourcing changes need a clear hypothesis and consistent measurement | Experiment plan, role-criteria map, measurement definitions, and evidence-based review |
| [AI Interview Coverage Planner](prompts/interview-coverage-planner.md) | Interview loops need clear ownership and complete coverage of approved hiring criteria | Coverage matrix, session plan, interviewer briefs, candidate-facing agenda, and gap review |
| [AI Hiring Funnel Diagnostic](prompts/hiring-funnel-diagnostic.md) | Funnel numbers need validation and context before a search reset | Cohort checks, conversion analysis, investigation questions, and an action plan; supports manual inputs, approved CSV uploads, and ATS integration planning |
| [Technical Role Learning Sprint](prompts/technical-role-learning-sprint.md) | Recruiters need to learn unfamiliar technical roles quickly | Plain-English role guide, intake questions, candidate probes, sourcing foundation, and learning plan |
| [Recruiter Phone Screen Copilot](prompts/recruiter-phone-screen-copilot.md) | Resumes, role criteria, and interview notes are difficult to translate into a consistent technical screen | Three tailored questions with anchored rubrics, plus a structured RPS assessment |
| [Hiring-manager intake synthesis](prompts/hiring-manager-intake.md) | Intake notes are inconsistent or incomplete | Structured search brief and calibration questions |
| [Candidate outreach generator](prompts/candidate-outreach.md) | Outreach becomes generic at scale | Personalized, evidence-based message |
| [Interview debrief synthesis](prompts/interview-debrief.md) | Feedback is scattered or vague | Competency-aligned summary with gaps flagged |
| [Responsible-AI checklist](governance/responsible-ai-checklist.md) | AI creates privacy, bias, or accuracy risks | Human-review and data-protection controls |

A fictional [Senior Software Engineering Manager phone-screen example](examples/recruiter-phone-screen-example.md) demonstrates the new workflow. A separate fictional [sample intake](examples/sample-intake.md) supports testing without candidate or employer data.

## Recruiter Phone Screen Copilot

The first end-to-end workflow accepts a resume and job description, identifies the three most important areas to validate, and always includes a role-relevant AI fluency question. Each question includes follow-up probes and an anchored four-level rubric.

After the screen, the recruiter can add raw notes or a transcript. The same workflow produces a structured RPS assessment, maps evidence to job requirements, flags gaps and contradictions, and provides an advisory recommendation for human review.

## Recommended workflow

1. Remove confidential, sensitive, and personally identifiable information.
2. Provide the model with the role criteria and relevant source material.
3. Request a structured output with clear evidence boundaries.
4. Review every statement for accuracy and unsupported inference.
5. Apply human judgment before communicating or making a decision.

## What AI should not decide

AI should not independently reject candidates, infer protected characteristics, manufacture candidate qualifications, determine culture fit, or replace structured human evaluation.

## About the author

Matthew Rojas is a Talent Acquisition leader with 15+ years of experience. At AWS, he helped scale a centralized recruiting organization from 3 to approximately 40 recruiters in seven months and reduced recruiter onboarding from eight weeks to four.

## Disclaimer

All examples are fictional and use synthetic data. This repository contains no confidential employer information or real candidate data. Adapt these workflows to your organization's legal, privacy, security, and employment requirements.
