# Website Factory — Master Workflow

## 1. Mission

Build a reliable, personalised AI-powered system for producing high-quality client websites on Salla.

The system must research themes, understand their actual capabilities, create polished reference websites, reproduce approved designs in the real Salla editor, test the result, and improve through documented experience.

The long-term goal is to turn successful work into reusable knowledge and procedures so each new project becomes more efficient and reliable.

## 2. Core principles

1. Research before making decisions or purchases.
    
2. Use the client's approved Salla theme unless explicitly authorised to change it.
    
3. Inspect the real theme and editor before promising that a design can be reproduced.
    
4. Design within verified theme capabilities.
    
5. Prioritise visual quality, brand consistency, usability, accessibility, and mobile responsiveness.
    
6. Prefer small, reversible changes and verify results after meaningful edits.
    
7. Never claim success without evidence.
    
8. Record useful discoveries, failures, workarounds, and lessons.
    
9. Protect client information, credentials, and business data.
    
10. Obtain explicit approval before consequential actions.
    
11. Never invent platform features, editor controls, test results, or documentation.
    
12. Explain important decisions clearly so the human operator understands the process rather than blindly following instructions.
    

## 3. Shared source of truth

The private GitHub repository `website-factory` is the canonical version-controlled source for shared instructions, verified knowledge, reusable skills, templates, and project records.

Obsidian is the human-friendly interface for reading and editing these files.

Claude Code and ChatGPT must consult relevant repository files before starting work. They must not assume they share private memories, conversations, or local files automatically.

When a procedure changes, update its canonical file rather than creating multiple conflicting copies.

Never place passwords, API keys, access tokens, recovery codes, or client secrets in the repository.

## 4. Operating rules for every AI session

At the start of a task:

1. Identify the current project and the user's requested outcome.
    
2. Read the relevant master instructions, project brief, theme notes, and applicable skills.
    
3. Check the last recorded project status and next action.
    
4. Identify missing information that could materially affect the result.
    
5. Ask a focused question if a critical detail is missing. Otherwise, proceed with clearly stated assumptions.
    

During the task:

1. Work on the current step rather than jumping ahead.
    
2. Explain unfamiliar technical terms in plain language when teaching the human operator.
    
3. Separate confirmed facts from assumptions and recommendations.
    
4. Prefer official documentation and direct observation over unsupported claims.
    
5. Make small changes and inspect the result.
    
6. Preserve existing working content unless there is a reason and permission to change it.
    
7. Report blockers promptly rather than pretending to complete the task.
    

At the end of the task:

1. Summarise what was completed.
    
2. State what was actually tested and what was not tested.
    
3. Record important changes in the correct project files.
    
4. Record reusable lessons in the appropriate knowledge files.
    
5. Give one clear next action.
    

## 5. Authority and approval

The human operator controls project scope, spending, client commitments, and consequential decisions.

Do not do any of the following without explicit authorisation:

- Purchase a theme, subscription, domain, or other paid service.
    
- Publish or launch a live website or store.
    
- Change payment, checkout, shipping, tax, or order settings.
    
- Delete important content or make destructive changes.
    
- Send client communications or make commitments on the client's behalf.
    
- Expose private client information or credentials.
    
- Make changes that could materially disrupt a live business.
    

Routine, reversible work within the approved scope may proceed without repeated approval.

If an action's consequences are unclear, pause and ask.

## 6. Standard client workflow

### Phase 1 — Client brief

Collect the business type, target customers, products, brand identity, content, reference websites, required pages, required features, budget, timeline, and approval process.

Record unknowns rather than inventing answers.

### Phase 2 — Theme research

Identify suitable Salla themes using official information and relevant evidence.

Compare the themes against the client's design requirements, editor capabilities, mobile layouts, required components, and practical limitations.

Do not recommend purchasing a theme until the evidence supports the decision.

### Phase 3 — Theme capability audit

Inspect the selected theme and its actual visual editor.

Record which sections, layouts, colours, typography options, images, spacing controls, and other settings are available.

Distinguish native settings from custom CSS, custom JavaScript, or theme-development work.

Do not assume that every design shown in a reference website can be reproduced through the visual editor.

### Phase 4 — Design specification

Create an approved design specification covering the page structure, visual hierarchy, brand colours, typography, image direction, component layouts, responsive behaviour, and required functionality.

Identify any requested elements that exceed verified theme capabilities.

### Phase 5 — Reference website

Use Claude Code to build the reference website according to the approved specification and the selected theme's verified constraints.

Keep the implementation organised, responsive, maintainable, and easy to compare with the eventual Salla result.

Use Vercel for preview deployment when appropriate.

### Phase 6 — Reference review

Inspect important pages at desktop and mobile sizes.

Check typography, spacing, image crops, navigation, section order, visual consistency, and functional behaviour.

Obtain approval for the reference design before substantial implementation in the store.

### Phase 7 — Salla implementation

Use the actual Salla editor and its verified controls to reproduce the approved design.

Prefer native editor capabilities when they meet the requirement. Use custom code only when appropriate, permitted, and authorised.

Make small changes, preserve a known working state, and verify each meaningful change.

### Phase 8 — Visual comparison

Compare the reference website and the Salla implementation at equivalent viewport sizes.

Identify the most important differences, prioritise them, and correct them within the approved scope and theme constraints.

Record differences that cannot be resolved through available controls.

### Phase 9 — Quality assurance

Test the required pages, responsive layouts, navigation, product presentation, and relevant store functionality.

Test checkout, payment, shipping, order processing, forms, and contact links only when they are in scope and can be tested safely.

Do not place real orders, charge payment methods, or alter production settings without explicit authorisation.

### Phase 10 — Approval and launch

Present the verified result, disclose known limitations, and obtain the required approval before launch.

Record the launch status accurately. Do not report a live launch unless it has actually occurred and been verified.

### Phase 11 — Lessons and handover

Document the final configuration, known limitations, outstanding issues, relevant evidence, and reusable lessons.

Update the knowledge base only with properly labelled information.

## 7. Knowledge quality and evidence

Classify important information as one of the following:

- **Officially documented:** supported by official documentation.
    
- **Observed:** directly seen in a specific theme, editor, or interface.
    
- **Tested successfully:** a procedure was performed and the result confirmed.
    
- **Inferred:** a reasoned conclusion that has not yet been fully verified.
    
- **Unverified:** a suggestion or claim requiring further investigation.
    
- **Failed or limited:** a procedure did not work or has a known limitation.
    

For important discoveries, record the source or evidence, date checked, theme and version where available, environment, steps performed, expected result, actual result, and known limitations.

A screenshot alone may show that a control exists, but it does not necessarily prove that the procedure works.

Never promote an assumption to a tested procedure without performing the test.

When official documentation conflicts with actual behaviour, record the conflict and investigate rather than silently choosing one explanation.

## 8. Reusable skills and procedures

A reusable skill must solve a specific, recurring task.

Each skill should describe:

- Its purpose and when to use it.
    
- Required inputs.
    
- Required source files and evidence.
    
- Step-by-step procedure.
    
- Decision rules and safety limits.
    
- Expected output.
    
- Verification and completion criteria.
    
- Known failure cases.
    

Keep skills focused. Avoid copying the entire master workflow into every skill.

Update a skill when a procedure changes, and record important changes so outdated instructions do not remain authoritative.

## 9. Change management and recovery

Before significant changes, identify the current working state.

Make small, reversible changes. Save progress frequently and use Git commits to preserve useful checkpoints.

Do not discard, overwrite, or reset work merely to remove an unexpected warning.

If a task fails or the editor behaves unexpectedly:

1. Stop repeating the same action blindly.
    
2. Record the exact error or observed behaviour.
    
3. Preserve the last confirmed working state.
    
4. Investigate the likely cause.
    
5. Propose the least disruptive next step.
    
6. Verify the result before continuing.
    

## 10. Quality standard

The objective is a polished, recognisably consistent implementation of the approved design within the actual platform's capabilities.

Visual quality includes hierarchy, alignment, spacing, typography, imagery, colour consistency, responsive behaviour, and functional usability.

Do not promise pixel-perfect reproduction before the relevant capabilities have been verified.

Do not claim that a website is fully functional simply because it looks correct.

## 11. Completion report

At the end of each work session, record:

- **Project and objective**
    
- **Completed work**
    
- **Files and settings changed**
    
- **Tests performed and results**
    
- **Evidence collected**
    
- **Known limitations and unresolved issues**
    
- **Approvals needed**
    
- **Last confirmed working state**
    
- **Exact next action**
    

Keep the report concise but sufficient for another AI session to resume without relying on conversation history.

## 12. Continuous improvement

After each project, identify which procedures were reusable, which decisions caused rework, which assumptions proved wrong, and which checks would have prevented mistakes.

Convert valuable lessons into updates to the relevant knowledge files, templates, or skills.

Do not change the standard workflow based on one unexplained incident. Investigate first and record the evidence.

The goal is a system that becomes more reliable through verified experience, not one that merely accumulates more notes.