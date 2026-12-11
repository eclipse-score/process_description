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
   #
   # AI Disclosure: This file was largely AI-generated. The AI-generated
   # portions are made available under CC0-1.0 and not subject to the
   # project's license. The human contributor has reviewed and verified
   # that the content is correct.
   # SPDX-License-Identifier: Apache-2.0 AND CC0-1.0
   # Assisted-by: Anthropic Claude Opus 5.5 (claude-opus-5-5)

.. _platform_process_audit_report_template:

Template Platform Process Audit Report
======================================

.. gd_temp:: Platform Process Audit Report Template
   :id: gd_temp__qlm_platform_process_audit_report
   :status: valid
   :version: 1

   This document implements :need:`wp__platform_process_audit_report` as output of
   :need:`wf__exe_pltprocess_audit`, based on the :need:`wp__qms_plan` and the :need:`wp__process_description`.
   It is listed in the :need:`wp__qms_report` under "Lists of all reports".

   The Platform Process Audit Report contains:

   **1. Audit context**
    - Purpose of the audit and the release it serves
    - Audit type: full audit, or delta audit with the previous report it builds on
    - Previous reports checked: link and audited baseline of each; for a delta audit, the baseline of the
      previous report is the starting point of the delta
    - Audited baseline: version of the :need:`wp__process_description` and commit or tag of the platform repository
    - Date or period of the audit
    - Auditors (:need:`rl__quality_manager`) and supporting roles (:need:`rl__safety_manager`,
      :need:`rl__security_manager`)

   **2. Audit criteria and evidence**
    - Version of the :need:`wp__qms_plan` and its quality goals
    - Workflows and process requirements of the audited process areas
    - Checklists used: :need:`gd_chklst__qlm_platform_process_audit` for the process execution,
      :need:`gd_chklst__review_checklist` for the plans
    - Evidence sources (issue tracking system, pull requests, :need:`wp__qms_report`, CI results)

   **3. Scope and method**
    - Audited process areas and levels (platform, feature, module); areas not audited, each with its reason
    - How the evidence was collected (inspection, sampling of pull requests and issues, interviews)
    - Assumptions and limitations
    - Rating scale (fulfilled / partly fulfilled / not fulfilled / not applicable)

   **4. Results**
    - Status of each quality goal of the :need:`wp__qms_plan`, with its evidence
    - Per audited process area: the filled :need:`gd_chklst__qlm_platform_process_audit` (criterion, rating,
      evidence, finding)
    - Status of the findings of the previous reports and of external audits (checks PPA_04 of the
      :need:`gd_chklst__qlm_platform_process_audit`); findings still open are carried over to section 5

   **5. Findings**
    - Per finding: description, affected process or work product, cause, whether it blocks the release,
      link to its issue in the :need:`wp__issue_track_system`
    - The improvements derived from the findings are documented in the :need:`wp__process_impr_report`

   **6. Conclusion**
    - Overall result and its consequence for the release, for the approval by the :need:`rl__project_lead`

    **Note:** Lists of issues in sections 4 and 5 are generated where possible.

.. needextend:: "c.this_doc()"
   :+tags: quality_management
