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

.. _process_requirements:

Process Requirements
====================

.. gd_req:: Requirements Structure
   :id: gd_req__req_structure
   :status: valid
   :version: 1
   :tags: done_automation, structure
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6431[version==1], std_req__iso26262__support_6432[version==1]

   Requirements shall be hierarchically grouped into three levels.

   Following levels are defined:

      * Stakeholder requirement
      * Feature requirement
      * Component requirement

   Additionally there shall be the following logical groups of requirements:
      * Assumption of use requirement
      * Process requirement
      * Tool requirement

.. _process_requirement_attributes:

Process Requirement Attributes
------------------------------

.. gd_req:: Requirement attribute: UID
   :id: gd_req__req_attr_uid
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6425[version==1], std_req__iso26262__support_6432[version==1]

   Each requirement shall have a unique ID. It shall consist of three parts:

      * type of requirement
      * structural element (e.g. some part of the feature tree, component acronym)
      * keyword describing the content of the requirement.

   Consider the project's naming convention.

.. gd_req:: Requirement attribute: title
   :id: gd_req__req_attr_title
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6424[version==1]

   The title of the requirement shall provide a short summary of the description, but is not an "additional" requirement.

   This means for example that the word "shall" is not allowed in the title for all requirements.

.. gd_req:: Requirement attribute: description
   :id: gd_req__req_attr_description
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6424[version==1]

   Each requirement shall have a description.

   .. note::

      *ISO/IEC/IEEE/29148 - Systems and software engineering — Life cycle processes — Requirements engineering* defines general concepts including terms and examples for functional requirements syntax.

      The concepts shall apply.

.. gd_req:: Requirement attribute: type
   :id: gd_req__req_attr_type
   :status: valid
   :version: 1
   :tags: manual_prio_2, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]
   :complies: std_req__aspice_40__iic-17-00[version==1]

   Each requirement, apart from process and tool requirements, shall have a type of one of following options:

      * Functional
      * Interface
      * Process
      * Non-Functional

.. gd_req:: Requirements attribute: security
   :id: gd_req__req_attr_security
   :status: valid
   :version: 1
   :tags: manual_prio_2, attribute, mandatory
   :satisfies: wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]

   Each requirement, apart from process and tool requirements, shall have a security relevance identifier:

      * Yes
      * No

.. gd_req:: Requirement attribute: safety
   :id: gd_req__req_attr_safety
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :complies: std_req__iso26262__support_6421[version==1], std_req__iso26262__support_6425[version==1]
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]

   Each requirement, apart from process and tool requirements, shall have a automotive safety integrity level (ASIL) identifier:

      * QM
      * ASIL_B

.. gd_req:: Requirement attribute: status
   :id: gd_req__req_attr_status
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :complies: std_req__iso26262__support_6425[version==1]
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]

   Each requirement, apart from process and tool requirements, shall have a status:

      * valid
      * invalid

.. gd_req:: Requirement attribute: rationale
   :id: gd_req__req_attr_rationale
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1]

   Each stakeholder requirement shall provide an attribute called rationale.
   The rationale shall contain the reason why the requirement is needed.

.. gd_req:: Requirement attribute: valid_from
   :id: gd_req__req_attr_valid_from
   :status: valid
   :version: 2
   :tags: manual_prio_2, attribute
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1]
   :complies: std_req__aspice_40__SWE-1-BP2[version==1], std_req__aspice_40__iic-17-54[version==1]

   Stakeholder and feature requirements shall and component requirements can have a validity attribute that tells
   from which milestone onwards the requirement is part of a feature.

   This validity attribute is defined as including the defined milestone.

   Milestone should be a valid platform release version tag, e.g. v1.0.2 as defined in
   Platform Release planning. If a requirement is not planned already this can also be a potential future milestone.
   The corresponding requirement is valid from the defined milestone, including it.

.. gd_req:: Requirement attribute: valid_until
   :id: gd_req__req_attr_valid_until
   :status: valid
   :version: 2
   :tags: manual_prio_2, attribute, optional
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1]
   :complies: std_req__aspice_40__SWE-1-BP2[version==1], std_req__aspice_40__iic-17-54[version==1]

   Stakeholder, feature and component requirements can have a validity attribute that tells
   until which milestone the requirement is part of a feature.

   This validity attribute is defined as excluding the defined milestone.

   Milestone shall be a valid platform release version tag, e.g. v1.0.2 as defined in
   Platform Release planning.
   The corresponding requirement is valid up to, but not including, the defined milestone..

.. _process_requirement_linkage:

Process Requirement Linkage
'''''''''''''''''''''''''''

.. gd_req:: Requirement Linkage
   :id: gd_req__req_linkage
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute
   :complies: std_req__iso26262__support_6432[version==1], std_req__aspice_40__SWE-1-BP5[version==1]
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1]

   Requirements shall be linked to its adjacent level via the attribute derived_from.

      * stakeholder requirements <- feature requirements
      * feature requirements <- component requirements
      * process requirements or stakeholder requirements <- tool requirements

.. gd_req:: Requirement Linkage to AoU
   :id: gd_req__req_linkage_aou
   :status: valid
   :version: 1
   :tags: manual_prio_1, attribute, optional
   :complies: std_req__iso26262__support_6432[version==1], std_req__aspice_40__SWE-1-BP5[version==1]
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   Requirements shall be linked to AoU via the attribute covers, if they already cover these.

      * AoU <- feature requirements
      * AoU <- component requirements

   Note: "Already" illustrates the understanding that AoU come from used (external) components
   which appear later in the development (after deciding an architecture).

.. gd_req:: Requirement Traceability
   :id: gd_req__req_traceability
   :status: valid
   :version: 1
   :tags: done_automation, attribute
   :complies: std_req__iso26262__support_6432[version==1], std_req__aspice_40__SWE-1-BP5[version==1]
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1]

   Bi-directional traceability shall be provided by adding a "back-link" via attribute derives (i.e. make a <-> out of the <- in :need:`gd_req__req_linkage`).

.. gd_req:: Requirement attribute: link to source code
   :id: gd_req__req_attr_impl
   :status: valid
   :version: 1
   :tags: done_automation, attribute
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   It shall be possible to link requirements to source code and automatically include a link to the respective line of code in the attribute source_code_link.

.. gd_req:: Requirement attribute: link to test
   :id: gd_req__req_attr_testlink
   :status: valid
   :version: 1
   :tags: done_automation, attribute
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6433[version==1], std_req__iso26262__software_944[version==1]

   It shall be possible to link requirements to tests and automatically include a link to the test case in the attribute testlink.

.. gd_req:: Requirement attribute: complete test coverage
   :id: gd_req__req_attr_test_covered
   :status: valid
   :version: 3
   :tags: prio_1_automation, attribute, optional
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6433[version==1], std_req__iso26262__software_944[version==1], std_req__aspice_40__iic-13-51[version==1]

   It shall be possible to specify if a requirement is completely satisfied by the linked test case(s).

      * Yes
      * No

   The attribute should not be maintained manually on the requirement. It shall be derived automatically
   based on all test sets declared via FullyVerifies and, where needed, RequiredForFullyVerifying
   (see :need:`gd_req__verification_link_tests`) and the current test results, as defined in
   :need:`gd_req__verification_fully_verified`. Without a FullyVerifies declaration, the derived value is No.

.. gd_req:: Requirement attribute: versioning
   :id: gd_req__req_attr_version
   :status: valid
   :version: 2
   :tags: manual_prio_1, attribute, mandatory
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6425[version==1], std_req__iso26262__support_6434[version==1], std_req__iso26262__support_8453[version==1]

   A versioning for requirements and AoU shall be provided. For this all significant attributes shall be taken into account: see :ref:`requirement_versioning`

.. gd_req:: Requirement invalidation
   :id: gd_req__req_invalidation
   :status: valid
   :version: 1
   :tags: manual_prio_2, attribute
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1], wf__req_feat_aou[version==1], wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6432[version==1]

   If a requirement or AoU is withdrawn for all releases, it shall be set to status invalid and all
   references to it shall be removed or redirected to its successor in the same pull request. This covers
   links of other needs, links of tests (PartiallyVerifies, FullyVerifies), links of code and references in
   descriptions (``:need:``).

   Note: The links of needs and tests are checked automatically by :need:`gd_req__req_linkage_status` and
   :need:`gd_req__verification_link_status`. Links of code and references in descriptions are checked in the
   review of the pull request.

.. gd_req:: Requirement release scope
   :id: gd_req__req_release_scope
   :status: valid
   :version: 1
   :tags: prio_3_automation, attribute
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6432[version==1]

   A requirement or AoU shall be part of a platform release vN if its status is valid and vN lies within
   its validity range: valid_from <= vN < valid_until (see :need:`gd_req__req_attr_valid_from` and
   :need:`gd_req__req_attr_valid_until`). A missing valid_until does not limit the range. A requirement
   without own validity attributes inherits the range of the requirements it is derived from.

   The documentation, traceability, checks and verification coverage of a release shall only consider
   the requirements and AoUs in its scope.

   For the reference integration, the scope is determined by the platform release version it is
   based on. Requirements and AoUs outside this scope are not taken into its requirements set.
   E.g. for an integration based on v2.1, a valid requirement with valid_until v2.2 is included,
   while requirements with valid_until v2.1 or valid_from v2.2 are excluded. Requirements with
   status invalid are excluded regardless of the release. So an older integration baseline can still
   include a requirement which is no longer in the scope of a newer platform release.

   A requirement keeps status valid when its valid_until milestone is reached, as it is still in force
   for earlier releases which may still be in use and maintained. From then on it may be deleted from the
   main branch; its specification stays available in the release branches and tags of the earlier
   releases. Status invalid is only used for requirements which are withdrawn for all releases (see
   :need:`gd_req__req_invalidation`).

.. _process_requirement_checks:

Process Requirements Checks
'''''''''''''''''''''''''''

.. gd_req:: Requirement check: suspicious
   :id: gd_req__req_suspicious
   :status: valid
   :version: 4
   :tags: prio_2_automation, check
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6434[version==1], std_req__aspice_40__iic-13-51[version==1]

   Based on the requirement versioning it shall be checked if a requirement was updated but not the linked tests and code.

.. gd_req:: Requirements mandatory attributes provided
   :id: gd_req__req_check_mandatory
   :status: valid
   :version: 1
   :tags: done_automation, check
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]

   It shall be checked if all mandatory attributes for each requirement is provided by the user. For all requirements following attributes shall be mandatory:

   .. needtable:: Overview mandatory requirement attributes
      :filter: "mandatory" in tags and "attribute" in tags and "requirements_engineering" in tags and type == "gd_req" and is_external == False
      :style: table
      :columns: title
      :colwidths: 30

   There is one exception from the above: "rationale" attribute is mandatory only for stakeholder requirements.

.. gd_req:: Requirements no weak words
   :id: gd_req__req_desc_weak
   :status: valid
   :version: 1
   :tags: done_automation, check
   :satisfies: wf__req_stkh_req[version==1],
               wf__req_feat_req[version==1],
               wf__req_comp_req[version==1],
               wf__req_tool[version==1],
               wf__req_feat_aou[version==1],
               wf__req_comp_aou[version==1]

   It shall be ensured that no *weak words* are contained in the requirement description for:

   * Stakeholder Requirements
   * Feature Requirements
   * Component Requirements
   * Tool Requirements

   List of these weak words: just, about, really, some, thing, absolutely (to be extended)


.. gd_req:: Requirements linkage level
   :id: gd_req__req_linkage_fulfill
   :status: valid
   :version: 1
   :tags: done_automation, check
   :complies: std_req__iso26262__support_6432[version==1], std_req__aspice_40__iic-13-51[version==1]
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   Every feature- and component requirement shall be linked to at least one parent requirement according to the defined traceability scheme:

   :ref:`traceability concept for requirements`

.. gd_req:: Requirements mandatory architecture linkage
   :id: gd_req__req_linkage_architecture_mandatory
   :status: valid
   :version: 1
   :tags: done_automation, check
   :complies: std_req__iso26262__support_6423[version==1]
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   Every feature- and component requirement shall be linked via satisfied_by at least to one valid architectural element on the same level.

   * feat_req -> feature (feat)
   * comp_req -> component (comp)

.. gd_req:: Requirements linkage architecture
   :id: gd_req__req_linkage_architecture
   :status: valid
   :version: 1
   :tags: prio_3_automation, check
   :complies: std_req__iso26262__support_6423[version==1]
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   It shall be checked if every feature requirement is linked via fulfilled_by at least to one valid architectural diagram/interface on the same level.
   This should also include requirement type checking:

   * If the requirement is of type "Functional" it shall be linked to architecture diagram elements.
   * If the requirement is of type "Interface" it shall be linked to architecture interface elements.

   Note that the linking done via "fulfils" from the architecture element to the requirement as described for example in :ref:`allocate_feature_requirements`.

.. gd_req:: Requirements linkage architecture switch
   :id: gd_req__req_linkage_architecture_switch
   :status: valid
   :version: 1
   :tags: prio_3_automation, check
   :complies: std_req__iso26262__support_6423[version==1]
   :satisfies: wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   The check :need:`gd_req__req_linkage_architecture` shall only be enabled for a release build, otherwise it would block creating requirements first without architecture.

.. gd_req:: Requirements linkage safety
   :id: gd_req__req_linkage_safety
   :status: valid
   :version: 1
   :tags: done_automation, check
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]
   :complies: std_req__iso26262__support_6422[version==1]

   It shall be checked that (child) QM requirements (Safety == QM) can not be linked against a (parent) safety requirement (Safety != QM).

   Note: This ensures that safety requirements are properly derived into their children. Also a mix of safe and QM aspects in a parent is avoided by this.

.. gd_req:: Requirements linkage security
   :id: gd_req__req_linkage_security
   :status: valid
   :version: 1
   :tags: prio_2_automation, check
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1]

   It shall be checked that every security relevant requirement (Security == YES) which has child
   requirements has at least one security relevant child requirement (Security == YES).

   Note: Unlike :need:`gd_req__req_linkage_safety`, a child which is not security relevant may be
   derived from a security relevant parent, because a parent is commonly refined into security and
   non-security aspects. What the check prevents is the security aspect being lost in the refinement.

.. gd_req:: Requirements linkage status
   :id: gd_req__req_linkage_status
   :status: valid
   :version: 1
   :tags: prio_2_automation, check
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1], wf__req_comp_req[version==1], wf__req_feat_aou[version==1], wf__req_comp_aou[version==1]
   :complies: std_req__iso26262__support_6432[version==1]

   It shall be checked that every link attribute (e.g. derived_from, satisfies, covers) of a valid
   requirement or AoU (status == valid) contains at least one valid need (status == valid).

   If the linked needs have validity attributes (:need:`gd_req__req_attr_valid_from`,
   :need:`gd_req__req_attr_valid_until`), the validity range of the linking requirement or AoU shall lie
   within the validity range of at least one valid linked need per link attribute (e.g. a requirement
   valid_from v2.0.0 shall not be derived only from a requirement valid_until v2.0.0). So in every release
   a linked need is also part of the release scope (see :need:`gd_req__req_release_scope`).

   A finding of this check shall fail the documentation build. Additional links to invalid needs shall be
   reported as a warning.

   Note: Without this check a valid requirement may trace only to invalidated parents, so that the
   traceability looks complete although it ends in requirements which are no longer in force.

.. gd_req:: Requirements validity
   :id: gd_req__req_validity
   :status: valid
   :version: 2
   :tags: prio_3_automation, check
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1]

   Validity attributes (:need:`gd_req__req_attr_valid_from` and :need:`gd_req__req_attr_valid_until`) shall be
   checked for correctness (i.e. they denote an existing milestone) and consistency (e.g. the until is not
   before from).

   Requirements which are not in the scope of the next release (see :need:`gd_req__req_release_scope`), i.e.
   future requirements with valid_from after the next milestone, shall only be checked formally:

   * Always checked: attributes, IDs, link types, parent linkage and link status, e.g.
     :need:`gd_req__req_check_mandatory`, :need:`gd_req__req_desc_weak`, :need:`gd_req__req_linkage_fulfill`,
     :need:`gd_req__req_linkage_safety`, :need:`gd_req__req_linkage_security`,
     :need:`gd_req__req_linkage_status` and the validity checks above.
   * Only checked for requirements in the scope of the next release (completeness): architecture allocation
     (:need:`gd_req__req_linkage_architecture_mandatory`, :need:`gd_req__req_linkage_architecture`,
     :need:`gd_req__req_linkage_architecture_switch`), linked child requirements
     (:need:`gd_req__req_link_complete`), linked tests and code (:need:`gd_req__req_suspicious`) and
     verification coverage.

Process Requirements Monitoring
'''''''''''''''''''''''''''''''

.. gd_req:: Requirement linkage complete
   :id: gd_req__req_link_complete
   :status: valid
   :version: 1
   :tags: prio_3_automation, monitor
   :satisfies: wf__req_stkh_req[version==1], wf__req_feat_req[version==1]
   :complies: std_req__iso26262__support_6431[version==1], std_req__aspice_40__iic-13-51[version==1]

   Valid stakeholder and feature requirements shall be reported which are not linked by a valid child requirement
   (i.e. no valid feature, component requirement has a derived_from link pointing to those).

.. needextend:: "c.this_doc()"
   :+tags: requirements_engineering
