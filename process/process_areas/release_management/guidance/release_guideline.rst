..
   # *******************************************************************************
   # Copyright (c) 2025 Contributors to the Eclipse Foundation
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

Guideline
#########

.. gd_guidl:: Release Management Guideline
   :id: gd_guidl__rel_management
   :status: valid
   :version: 3
   :complies: std_req__iso26262__software_1041[version==1],
              std_req__iso26262__management_6424[version==1],
              std_req__iso26262__management_64131[version==1],
              std_req__iso26262__management_64132[version==1],
              std_req__iso26262__management_64133[version==1],
              std_req__iso26262__management_64134[version==1],
              std_req__iso26262__management_64135[version==1],
              std_req__aspice_40__SPL-2-BP7[version==1]

.. _workflow_release:

Software Module Release
-----------------------

1. **Repository Management**:

   * Each software module is contained in one repository.
   * Ensure that the repository follows the standard naming conventions and structure.

2. **Release Planning**:

   * Create a release plan for each software module.
   * The release plan should include timelines, milestones, and deliverables.
   * Coordinate with other module owners and platform to align release schedules.

3. **Development and Testing**:

   * According process, cross functional teams implement and test.
   * Check the :need:`wp__verification_module_ver_report` to ensure that all tests pass before proceeding to the release.
   * In case of failed test, evaluate and possibly justify their failure.

4. **Release Preparation**:

   * Update the version number according to the versioning policy of your module's delivery container (defined in release management part of the :need:`gd_temp__platform_mgmt_plan`).
   * Prepare release notes documenting the changes, improvements, and bug fixes.
   * Check if all planned configuration items are in correct state (i.e. work products are valid, external libraries/tools are used in the correct released version).
   * Ensure the module's safety package is available and complete.
   * Confirm the process conformance check has been performed (:need:`wf__exe_featprocess_conformance_checks`, documented in :need:`wp__qms_report`) and that the required work product reviews have been completed and passed (:need:`wf__exe_wp_review`, documented in :need:`wp__verification_module_ver_report`), with no work products left in draft or template state.
   * Tag the release in the repository.

5. **Release Execution**:

   * Create a release in the repository release branch and attach the release notes. For this consider the `Howto Release <https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository/>`_
   * Notify the project lead circle about the release for approval.
   * One of the project leads will give a review approval for the release note in the versioning tool, which is equivalent to his signing the release.


Platform Release
----------------

1. **Integration of Software Modules**:

   * The platform release integrates various software modules.
   * Ensure that all software modules are released and tagged before the platform release.

2. **Platform Release Planning**:

   * Create a platform release plan that consumes the timelines from the software module release plans.
   * Define the overall release schedule, including major and minor releases.

3. **Development and Testing**:

   * Integrate the software modules release candidates into the platform.
   * Conduct comprehensive testing to ensure compatibility and stability.
   * Check the :need:`wp__verification_platform_ver_report` to ensure that all tests pass before proceeding to the release.
   * Address any integration issues promptly to initiate bugfixing of the modules.
   * In case of still failed test, evaluate and possibly justify their failure.

4. **Release Preparation**:

   * Check if modules are released.
   * Update the platform version number according to the versioning policy (defined in release management part of the :need:`gd_temp__platform_mgmt_plan`).
   * Prepare platform release notes summarizing the updates from all integrated software modules.
   * Check if all planned configuration items are in correct state (i.e. work products are valid, external libraries/tools are used in the correct released version).
   * Ensure the relevant safety packages are available and complete.
   * Confirm the process conformance check has been performed (:need:`wf__exe_featprocess_conformance_checks`, documented in :need:`wp__qms_report`) and that the required work product reviews have been completed and passed (:need:`wf__exe_wp_review`, documented in :need:`wp__verification_platform_ver_report`), with no work products left in draft or template state.
   * Create/Maintain Platform Handbook for the release.
   * Tag the platform release in the repository.

5. **Release Execution**:

   * Create a release in the repository release branch and attach the platform release notes. For this consider the `Howto Release <https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository/>`_
   * Notify the project lead circle about the release for approval.
   * One of the project leads will give a review approval for the release note in the versioning tool, which is equivalent to his signing the release.
   * Publish within Eclipse SDV.


.. _yanking_module_versions:

Yanking Module Versions
-----------------------

Yanking a module version in the project's module registry can break builds that depend on it.
This procedure applies to all module versions, including internal and released versions.

1. **Assess and propose**:

   * Identify the affected module and versions, the serious bug or security vulnerability,
     the expected impact on dependent builds, and any available workaround or replacement.
   * Track the problem and proposed yank in the issue tracking system, subject to the
     confidentiality requirements for security vulnerabilities.

2. **Agree on the yank**:

   * Present the proposed yank, its reason and expected impact to the
     :need:`Project Lead <rl__project_lead>` and obtain approval before yanking the version.
   * For urgent or confidential cases, approval may be obtained asynchronously through the
     tracked issue or a private security advisory, with the Security Team involved.
   * Record the approval and the communication context as
     :need:`Communication Evidence <wp__communication_evidence>`, respecting security
     confidentiality requirements. Include the decision in the next applicable project meeting
     or status record where one exists.

3. **Inform all parties**:

   * Identify the parties to inform, including affected users, integrators and maintainers.
     Communicate the decision, affected module and versions, expected build impact and any
     available workaround or replacement.
   * Follow :ref:`prm_notifications` to notify affected parties and record the notifications
     as :need:`Communication Evidence <wp__communication_evidence>`. Notify before the yank
     where possible, or as soon as possible afterwards.
   * For vulnerabilities, coordinate communication with the Security Team and follow the
     confidential reporting and disclosure requirements in :ref:`guideline_security_management`.

4. **Execute and follow up**:

   * After approval, the module registry :need:`Committer <rl__committer>` or designated
     codeowner updates the project's module registry to yank the agreed module versions.
     Record the change in the tracking record and verify that it reflects the decision.
   * Track the resolution and communicate relevant updates, such as a replacement version or
     workaround, to affected parties.


Tracking and Communication
---------------------------

1. **Tracking**:

   * Use the project management tools to track the progress of software module releases and the platform release.
   * Maintain a release calendar to visualize the timelines and milestones.

2. **Communication**:

   * Regularly update all stakeholders on the release status as part of the project lead circle.
   * Hold periodic meetings to discuss progress, issues, and dependencies within the project lead circle.
   * meeting definition and schedule is defined in the projects's platform management plan, as defined in :need:`gd_guidl__platform_mgmt_plan`.

Release Handbook
----------------

.. gd_guidl:: Release Handbook
   :id: gd_guidl__rel_handbook
   :status: valid
   :version: 1
   :complies: std_req__iso26262__software_1041[version==1]

   The release handbook incorporates an overview including a tutorial to explain the usage of the released software.
   It extends as a decent documentation for users and contributors beyond the pure release notes created according to the template :need:`gd_temp__rel_plat_rel_note`.

   It is intended to contain:

   * Overview of the technologies used within the project
   * Software architecture overview
   * Module structure overview
   * Integration process
   * Getting started guide
   * Contribution guide

   By this the software integration approach becomes clear and reflects the dependencies and functional unit integration of the various modules.
   It also describes how to build and run the software for the various target systems such as simulation, hardware architectures, and operating system(s).


Templates
=========

For the release note a template has been created for module level and for platform level.

.. list-table:: Overview
   :header-rows: 1
   :widths: 37, 37

   * - Project scope
     - Template
   * - Module Release Notes
     - :need:`[[title]] <gd_temp__rel_mod_rel_note>`
   * - Platform Release Notes
     - :need:`[[title]] <gd_temp__rel_plat_rel_note>`

The above templates shall be used

.. needextend:: "c.this_doc()"
   :+tags: release_management
