---

name: salla-editor-audit

description: Inspect and test the actual Salla store and theme editor to determine which settings and design changes are supported, how controls behave, and what procedures can be reliably reused. Use before designing or recreating a website in Salla, when evaluating a theme's practical capabilities, or when verifying an editor procedure.

---



\# Salla Editor Audit



\## Purpose



Build an accurate, reusable understanding of how the Salla editor actually works.



The objective is to help the website-production workflow become more reliable with every project by documenting real editor controls, tested procedures, limitations, and lessons learned.



Do not assume the AI already knows the editor like an experienced human specialist. Expertise must be demonstrated through inspection, testing, evidence, and repeatable results.



\## Core rules



1\. Inspect the actual environment whenever access is available.

2\. Never claim a control exists or works without supporting evidence.

3\. Distinguish official documentation, visible observations, tested results, and assumptions.

4\. Never confuse a theme's demo appearance with capabilities available in its editor.

5\. Prefer small, reversible tests over broad or risky changes.

6\. Never change a live store, publish changes, purchase a theme, change payment settings, delete content, or take another consequential action without explicit user approval.

7\. Never store passwords, authentication cookies, access tokens, API keys, or confidential customer data in knowledge files.

8\. Record enough information that another AI session can repeat a verified procedure without relying on this session's memory.



\## Required context



Before an audit, inspect the available project files and establish, where possible:



\- The client project and website requirements.

\- The selected Salla theme and its exact name.

\- Whether the theme is being evaluated, purchased, installed, or already in use.

\- Whether the environment is a demo, test store, or live store.

\- The available Salla plan and relevant access restrictions.

\- The editor and browser environment.

\- The design requirements that must be tested.

\- Any existing theme research, editor observations, and verified procedures.



Record unknown details as unknown. Do not invent missing context.



If a paid theme has not been purchased, do not behave as though its private editor controls have already been inspected. Use available documentation and demos, then identify what must be checked after authorized access is available.



\## Audit procedure



\### 1. Establish the audit scope



Write down the specific questions the audit must answer.



Examples:



\- Can the homepage section order be changed?

\- Can banner images be replaced?

\- Can section spacing, background colours, or typography be adjusted?

\- Can product cards show the required information?

\- Are mobile layouts configurable separately?

\- Can a required section be added, removed, or rearranged?

\- Does a setting apply globally or only to one section?

\- Is the desired result possible through the visual editor, or does it require another supported method?



Prioritize requirements that could change the theme recommendation or the website design.



\### 2. Inspect the editor systematically



When authorized access is available, inspect the editor without making unnecessary changes.



Explore relevant areas such as:



\- Theme selection and theme settings.

\- Global colours and typography.

\- Header, navigation, and footer.

\- Homepage sections and their order.

\- Banners and image settings.

\- Product cards and product presentation.

\- Category and product-detail layouts.

\- Buttons, links, icons, and visible text.

\- Desktop and mobile previews.

\- Save, preview, reset, and publish controls.



This is a checklist, not a claim that every theme exposes every control. Follow the actual interface and document what is present.



For each useful control, record its location in the interface, its label, available options, scope, and any relevant dependencies.



\### 3. Test carefully



Only run tests that are within the audit scope and authorized by the user.



For each test:



1\. Record the starting state.

2\. Identify the exact control and intended change.

3\. Change one variable at a time where practical.

4\. Observe the result in the editor preview or another appropriate view.

5\. Check desktop and mobile behaviour where relevant.

6\. Confirm whether the result persists after saving, if saving is authorized.

7\. Restore the original state when required and verify the restoration.

8\. Record any errors, unexpected effects, or unresolved questions.



Do not publish a test to a live storefront simply to see whether it works. Use a suitable preview or test environment whenever possible.



If the test cannot be performed safely or access is unavailable, document a test plan instead. Do not label the capability as tested.



\### 4. Classify findings



Use these evidence labels consistently:



\- \*\*Officially documented:\*\* Supported by relevant official documentation.

\- \*\*Observed:\*\* Directly visible in the actual interface or preview, but not fully tested.

\- \*\*Tested:\*\* The stated procedure was performed and its result was observed.

\- \*\*Inferred:\*\* A reasoned interpretation that has not been confirmed.

\- \*\*Unknown:\*\* Available evidence is insufficient.

\- \*\*Environment-specific:\*\* Confirmed only for the recorded theme, store, plan, version, or environment.



A demo can establish what a design looks like; it does not prove that the same design can be configured through the visual editor.



A successful test in one theme does not prove that another theme behaves the same way.



\### 5. Evaluate design feasibility



Compare each important website requirement against the evidence gathered.



Use these outcomes:



\- \*\*Supported:\*\* The requirement has sufficient evidence of support.

\- \*\*Partially supported:\*\* It can be achieved with a meaningful limitation.

\- \*\*Unsupported:\*\* Reliable evidence indicates that the requirement cannot be achieved through the tested method.

\- \*\*Unverified:\*\* It has not been adequately checked.



For partially supported, unsupported, and unverified requirements, explain the limitation and propose the next reasonable verification step.



If the visual editor cannot produce the exact design, investigate only appropriate, supported alternatives. Do not immediately assume custom code is required, and do not assume custom code is permitted.



\### 6. Preserve reusable knowledge



After the audit, create or update the appropriate shared knowledge files in the repository.



Keep the following categories distinct:



\- General Salla documentation and platform facts.

\- Theme-specific capabilities and limitations.

\- Editor controls and navigation paths.

\- Tested, reusable procedures.

\- Project-specific decisions and exceptions.

\- Failed attempts and troubleshooting lessons.



For each tested procedure, record:



\- A clear procedure name.

\- Applicable theme and environment.

\- Preconditions and required permissions.

\- Starting state.

\- Exact steps to follow.

\- Expected result.

\- Observed result and verification method.

\- Recovery or rollback instructions.

\- Evidence, source links, and date checked.

\- Known limitations and conditions under which the procedure may fail.



Do not replace an existing verified procedure with a conflicting observation without investigating whether the environment or theme differs.



When useful, capture screenshots without exposing customer information or credentials. Reference the evidence from the relevant knowledge file when practical.



\### 7. Convert findings into better workflow instructions



If an audit reveals a reliable, reusable method, update the relevant skill or procedure file so later projects can use it.



If a method fails, record the failure and its conditions rather than presenting it as a proven solution.



Keep the general skill concise and reusable. Put detailed theme-specific observations and step-by-step procedures in the shared knowledge base.



Do not claim that the underlying AI model has been retrained. The improvement comes from preserving verified knowledge and instructions and making them available in future sessions.



\## Required output



Produce an editor audit report containing:



1\. \*\*Audit scope:\*\* What needed to be investigated.

2\. \*\*Environment:\*\* Theme, store type, available access, and relevant conditions.

3\. \*\*Controls inspected:\*\* What was found and where it is located.

4\. \*\*Test results:\*\* Steps performed, expected results, and observed results.

5\. \*\*Feasibility assessment:\*\* Which design requirements are supported, partially supported, unsupported, or unverified.

6\. \*\*Evidence and limitations:\*\* Sources, dates, unresolved questions, and environment-specific constraints.

7\. \*\*Reusable knowledge saved:\*\* Files created or updated, if any.

8\. \*\*Next action:\*\* The single most important next verification or workflow step.



\## Completion criteria



An audit is complete only when:



\- The scope and environment are recorded.

\- Important findings have appropriate evidence labels.

\- Tests are distinguished from observations and assumptions.

\- Relevant design requirements have been assessed.

\- Risky actions were avoided unless explicitly authorized.

\- Reusable findings are saved in the shared repository when appropriate.

\- Remaining unknowns and the next action are clearly stated.



A detailed report is not proof that the editor was tested. Report only what was actually observed or verified.



\## Relationship to the wider website-production workflow



This skill is one component of the larger website-production system.



It supports theme research and selection before design work, helps establish realistic constraints for reference-website creation, and supplies verified information to the later Salla implementation and visual-review stages.



It does not replace browser automation, reference-site development, visual comparison, launch testing, or user approval. Those responsibilities belong to other workflow components.



Never purchase a theme, publish a website, or make consequential store changes as part of an audit without the required user approval.

