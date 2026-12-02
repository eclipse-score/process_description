..
   # *******************************************************************************
   # Copyright (c) 2026 Contributors to the Eclipse Foundation
   #
   # See the NOTICE file(s) distributed with this work for additional
   # information regarding copyright ownership.
   #
   # This program and the accompanying materials are made available under the
   # terms of the Apache License Version 2.0 which is available at
   # https://www.apache.org/licenses/LICENSE-2.0
   #
   # SPDX-License-Identifier: Apache-2.0
   # *******************************************************************************

Release Note v2.3.0
===================

.. document:: Process description Release Note v2.3.0
  :id: doc__process_description_release_note_v230
  :status: valid
  :safety: ASIL_B
  :version: 1
  :security: YES
  :realizes: wp__module_sw_release_note
  :tags:

| **Module Name:** Process description
| **Release Tag:** v2.3.0
| **Origin Release Tag:** v2.2.3...v2.3.0
| **Release Date:** 2026-12-14


Overview
^^^^^^^^

The module process_description provides a process model establishing organization rules
for developing open source software in the automotive industry, which can be used in
safety and security context.

The process model provides processes, which conform to state-of the art standards

ASPICE 4.0
ISO 26262
ISO 21434
ISO PAS 8926

Disclaimer
----------

This release note does not "release for production", as it does not come with a safety
argumentation and a performed safety assessment.
The work products compiled in the safety package are created with care according to a
process satisfying standards, but the project, being a non-profit and open source
organization, can not take over any liability for its content.

Changes to the Module
^^^^^^^^^^^^^^^^^^^^^

New Features
------------

- Add AI usage guideline by @PandaeDo in https://github.com/eclipse-score/process_description/pull/851
- Add the contributor training to the Trainings page by @PandaeDo in https://github.com/eclipse-score/process_description/pull/854

Maturity Level 3 is achieved for:
Platform Management
Quality Management
Change Management
Release Management
Process Management
Requirements Engineering
Safety Analysis
Configuration Management
Documentation Management

The process model contains

- General concepts e.g. for Building Blocks and their traceability
- Process meta model for proper modeling
- Process areas covering the required standards
- Roles, Work Products, Workflows defining the process areas
- Standard overview and coverage information
- Folder templates for simplifying deployment for users
- Glossary
- Release Notes

Improvements
------------

- fix: forwards-compatible filter- #907⁠ by @a-zw in https://github.com/eclipse-score/process_description/pull/907
- Update audit 8 status by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/906
- Mark architecture checks as automated- #905⁠ by @RolandJentschETAS in https://github.com/eclipse-score/process_description/pull/905
- Update dependency score_docs_as_code to v9.2.0 by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/903
- Release Notes v2.3.0 planned for score v1.0 by @masc2023 in https://github.com/eclipse-score/process_description/pull/901
- chore(bazel): Remove Java 17 pins for docs by @AlexanderLanin in https://github.com/eclipse-score/process_description/pull/886
- Update dependency score_docs_as_code to v9.1.1 by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/887
- add initial version of technical workflows and pilot example by @masc2023 in https://github.com/eclipse-score/process_description/pull/876
- release/config mgt: let project define release branch approval and naming by @PandaeDo in https://github.com/eclipse-score/process_description/pull/867
- Link the platform DFA to the features it analyses by @PandaeDo in https://github.com/eclipse-score/process_description/pull/894
- Update some tool implementation tags by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/902
- Implement required_for_fully_verifying in verification process by @pahmann in https://github.com/eclipse-score/process_description/pull/890
- Update dependency score_docs_as_code to v9 by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/875
- Small fix linking safety analysis by @PandaeDo in https://github.com/eclipse-score/process_description/pull/877
- Fix template links in Security Plan work products by @CryptoNutcase in https://github.com/eclipse-score/process_description/pull/879
- Use security analyses as input to Security Manual workflow by @CryptoNutcase in https://github.com/eclipse-score/process_description/pull/882
- Remove "comp fulfils" link from building blocks view by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/881
- Correct description of source code link by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/883
- Update gd_req__arch_attr_fulfils shall -> should by @RolandJentschETAS in https://github.com/eclipse-score/process_description/pull/884
- Add draft status to safety analysis by @PandaeDo in https://github.com/eclipse-score/process_description/pull/885
- standards references formatting fix by @pahmann in https://github.com/eclipse-score/process_description/pull/860
- Update dependency score_docs_as_code to v8.7.0 by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/868
- Align doc_tool version attributes with docs-as-code metamodel (#811) by @PandaeDo in https://github.com/eclipse-score/process_description/pull/870
- More precise tool checklist entry by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/871
- Add examples to improvement process by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/872
- Tailor out confirmation review requirements by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/873
- Update requirement validity description by @pahmann in https://github.com/eclipse-score/process_description/pull/874
- Require valid link targets for reqs and tests by @PandaeDo in https://github.com/eclipse-score/process_description/pull/864
- Update dependency score_docs_as_code to v8.6.0 by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/848
- Fixes to tool qualification template and checklist by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/855
- Tool Mgt require Version check by @aschemmel-tech in https://github.com/eclipse-score/process_description/pull/856
- chore(bazel): keep the declared version at 8.8.2 or newer by @eclipse-score-bot in https://github.com/eclipse-score/process_description/pull/857
- improvement update test levels by @RolandJentschETAS in https://github.com/eclipse-score/process_description/pull/853
- verification: expand test specification guidelines for clarity by @pahmann in https://github.com/eclipse-score/process_description/pull/859

Bug Fixes
---------

not applicable

Other changes by Label
----------------------

not applicable

Compatibility
^^^^^^^^^^^^^

Doc-as-code, module_template

For a detailed list checkout here: https://github.com/eclipse-score/process_description/blob/main/MODULE.bazel

Performed Verification
^^^^^^^^^^^^^^^^^^^^^^

Initial Safety Audit by external assessor teams for every process area.
The public report of the initial safety audit is available for review here:

:download:`Download the ECLIPSE-1902-152_2025-R087-Safety-Audit-Summary-SCORE-V4R0.pdf <./_assets/ECLIPSE-1902-152_2025-R087-Safety-Audit-Summary-SCORE-V4R0.pdf>`

Known Issues
------------

- Issue 1: Standard requirements and work products are not yet fully mapped to the process model, https://eclipse-score.github.io/process_description//main/standards/index.html
- Issue 2: External Audit report now available. 8 open actions, 7 recommendations, 1 audit not started yet, major findings for Confidence in the use of software tools
- Issue 3: Maturity level 2 no yet completed for security processes, but deploying is still ongoing also auditing per external auditor to achieve higher maturity levels, https://github.com/eclipse-score/process_description/issues/869

Known Vulnerabilities
---------------------

None

Upgrade Instructions
^^^^^^^^^^^^^^^^^^^^

As Building Blocks Meta Model is adapted and Templates are removed, consider to use the compatible doc-as-code version and the module templates from the module_template repository.
Updated with the latest doc-as-code version.

Contact Information
For any questions or support, please contact the SW Process Development Community (https://github.com/orgs/eclipse-score/discussions/108) or raise an issue/discussion.
