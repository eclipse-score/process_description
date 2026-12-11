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

.. _platform_process_audit_checklist:

Checklist Platform Process Audit
================================

.. gd_chklst:: Platform Process Audit Checklist
   :id: gd_chklst__qlm_platform_process_audit
   :status: valid
   :version: 1
   :complies: std_req__aspice_40__SUP-1-BP1[version==1],
              std_req__aspice_40__SUP-1-BP4[version==1],
              std_req__aspice_40__SUP-1-BP6[version==1],
              std_req__aspice_40__SUP-1-BP7[version==1]
   :tags: quality_management

   The :need:`rl__quality_manager` uses this checklist in :need:`wf__exe_pltprocess_audit` to check whether the
   processes are executed as described in the :need:`wp__process_description` and planned in the
   :need:`wp__platform_mgmt`. The plans themselves are checked with the :need:`gd_chklst__review_checklist`.
   The filled checklist is part of the :need:`wp__platform_process_audit_report`.

   Rate every check with fulfilled / partly fulfilled / not fulfilled / not applicable. Each rating names its
   evidence (issue, pull request, CI run, report). Each rating other than fulfilled or not applicable
   links its issue in the :need:`wp__issue_track_system`. A delta audit checks only the process areas and
   work products changed since the previous :need:`wp__platform_process_audit_report`, and always the
   checks PPA_00, PPA_02, PPA_03 and PPA_04.

.. note:: Many process requirements are checked in the CI pipeline. The audit uses the CI results as evidence
          and samples the content the CI cannot check.

Audit preconditions
^^^^^^^^^^^^^^^^^^^

.. list-table:: Audit preconditions
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Check Id
          - Acceptance criteria
          - Rating
          - Evidence / Remarks
          - Issue link
        * - PPA_00_01
          - Is the audited baseline identified (version of the process description, commit or tag of the
            platform repository)?
          -
          - The baseline is the release candidate of the release the audit serves.
          -
        * - PPA_00_02
          - Is the audit independent from the audited work?
          -
          - The auditing :need:`rl__quality_manager` does not audit work products they created or approved.
          -
        * - PPA_00_03
          - Are the audited process areas, levels (platform, feature, module) and samples defined, and is every
            area not audited argued?
          -
          - Compare with the process areas and work products listed in the :need:`wp__qms_plan` and the
            tailoring.
          -

Process execution per process area
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Fill this table once for every audited process area.

.. list-table:: Process execution per process area
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Check Id
          - Acceptance criteria
          - Rating
          - Evidence / Remarks
          - Issue link
        * - PPA_01_01
          - Are the workflows of the process area performed by their responsible role?
          -
          - Check the assignees of the related issues and the authors of the pull requests.
          -
        * - PPA_01_02
          - Are the results of the workflows approved by their approving role?
          -
          - Check the pull request approvals against the CODEOWNERS and the approving role of the workflow.
          -
        * - PPA_01_03
          - Are the process requirements of the process area met?
          -
          - Use the CI results for the automated checks; sample the manual ones.
          -
        * - PPA_01_04
          - Are the required work products available, with status valid and in the version used by the release?
          -
          - Compare with the work product lists of the :need:`wp__qms_plan`, the safety plan and the security
            plan.
          -
        * - PPA_01_05
          - Are the required reviews and inspections performed, with the given checklists, and are their
            findings closed?
          -
          - Sample the review evidence and the related issues.
          -
        * - PPA_01_06
          - Are the deviations from the process (tailoring, templates not used) argued and approved?
          -
          - Check the tailoring and the argumentation approved by the CODEOWNER.
          -

Quality goals
^^^^^^^^^^^^^

.. list-table:: Quality goals
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Check Id
          - Acceptance criteria
          - Rating
          - Evidence / Remarks
          - Issue link
        * - PPA_02_01
          - Is every quantitative quality goal of the :need:`wp__qms_plan` reached, within its allowed
            variation?
          -
          - Use the metric named per goal and the :need:`wp__qms_report`. Rate each goal separately.
          -
        * - PPA_02_02
          - Are the quality activities performed in the cadence the :need:`wp__qms_plan` defines?
          -
          - Check the conformance checks per feature release, the work product reviews and the trainings.
          -

Non-conformances and improvements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: Non-conformances and improvements
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Check Id
          - Acceptance criteria
          - Rating
          - Evidence / Remarks
          - Issue link
        * - PPA_03_01
          - Are the known non-conformances recorded as issues, with responsible and milestone?
          -
          - Check the issue tracking system and the release notes.
          -
        * - PPA_03_02
          - Are non-conformances that were not resolved in time escalated as defined in the
            :need:`wp__qms_plan`?
          -
          - Check the escalations in the issues.
          -
        * - PPA_03_03
          - Are the open non-conformances relevant for the release stated in the release note?
          -
          - Compare the open issues with the :need:`wp__platform_sw_release_note`.
          -
        * - PPA_03_04
          - Are the improvements of the :need:`wp__process_impr_report` planned, and is the effectiveness of the
            implemented ones validated?
          -
          - Check the improvement issues and their validation measure.
          -

Previous findings
^^^^^^^^^^^^^^^^^

.. list-table:: Previous findings
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Check Id
          - Acceptance criteria
          - Rating
          - Evidence / Remarks
          - Issue link
        * - PPA_04_01
          - Are the findings of the previous :need:`wp__platform_process_audit_report` closed, or planned with a
            reason?
          -
          - Check the issues linked in the previous report.
          -
        * - PPA_04_02
          - Are the findings of external audits and assessments closed, or planned with a reason?
          -
          - Check the safety audit report and the issues linked to it.
          -

.. needextend:: "c.this_doc()"
   :+tags: quality_management
