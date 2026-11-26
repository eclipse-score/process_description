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

.. _verification_process_reqs:

Process Requirements
====================

.. gd_req:: Linking Requirements to Tests
    :id: gd_req__verification_link_tests
    :status: valid
    :version: 3
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1]


    For linking test suites to requirements following metadata shall be used. Each field may contain multiple
    comma-separated values from the applicable levels below:

    * Verifies
        * PartiallyVerifies
        * FullyVerifies
        * RequiredForFullyVerifying (optional, only in combination with FullyVerifies)
    * Description
    * TestType
        * Requirements-based Test (requirements-based): unit, component, feature, platform
        * Interface Test (interface-test): unit, component, feature
        * Resource Usage Evaluation (resource-usage): feature
        * Fault Injection (fault-injection): unit, component, feature
    * DerivationTechnique
        * Analysis of design (design-analysis): unit, component, feature
        * Analysis of requirements (requirements-analysis): all levels
        * Analysis of boundary values (boundary-values): all levels
        * Analysis of equivalence classes (equivalence-classes): all levels
        * Fuzz testing (fuzz-testing): unit, component, feature
        * Error guessing based on knowledge or experience (error-guessing): all levels
        * Explorative testing (explorative-testing): feature, platform

    *PartiallyVerifies* expresses that the test covers some part of the linked requirement.
    Both *PartiallyVerifies* and *FullyVerifies* may link a test to multiple requirements.
    *FullyVerifies* identifies the requirements whose complete coverage is declared by this test.
    If *RequiredForFullyVerifying* is absent, this test alone fully covers each linked requirement.
    If *RequiredForFullyVerifying* is present, this test is the *anchor test*, and the anchor test together
    with all tests identified in *RequiredForFullyVerifying* collectively fully cover each linked requirement.
    The anchor test shall list the unique identifiers (see :need:`gd_guidl__verification_specification`)
    of all additionally required tests. Each listed test shall link to every requirement listed in the anchor test's
    *FullyVerifies*, via *PartiallyVerifies* or *FullyVerifies*. The anchor test is only the owner of this declaration.
    Neither *FullyVerifies* nor *RequiredForFullyVerifying* imply any execution result.

    The aggregated verdict is derived on build as defined in :need:`gd_req__verification_fully_verified`.

    More information can be found in the :need:`gd_guidl__verification_guide`, :need:`doc_concept__verification_process`,
    and :need:`gd_guidl__verification_specification` .

.. gd_req:: Linking Requirements to Tests (C++)
    :id: gd_req__verification_link_tests_cpp
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1],
               std_req__aspice_40__SWE-4-BP4[version==1],
               std_req__aspice_40__SWE-5-BP6[version==1],
               std_req__aspice_40__SWE-6-BP4[version==1]


    For linking C++ tests to requirements **record properties** shall be used. Attributes
    which are common for all test cases can be specified in the Setup Function (SetUp()), the other
    attributes which are specific for each test case need to be specified within the test case:

    A more detailed description of how to link code to requirements looks like is available in the :ref:`verification_template_cpp`


.. gd_req:: Linking Requirements to Tests (Python)
    :id: gd_req__verification_link_tests_python
    :status: valid
    :version: 2
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1],
               std_req__aspice_40__SWE-4-BP4[version==1],
               std_req__aspice_40__SWE-5-BP6[version==1],
               std_req__aspice_40__SWE-6-BP4[version==1]


    For linking python tests to requirements **metadata** shall be used.
    For this the 'add_test_properties' decorator has been provided.
    You need to add it to the test and fill out:

    * partially_verifies OR fully_verifies
    * required_for_fully_verifying (optional, only on an anchor test together with fully_verifies)
    * test_type
    * derivation_technique

    For allowed values for test_type & derivation_technique please check :need:`gd_req__verification_link_tests`
    Further more, this decorator will also check if your test has a `docstring` which should act as the description of the test.

    A more detailed description of how to link code to requirements looks like is available in the :ref:`verification_template_python`


.. gd_req:: Linking Requirements to Tests (Rust)
    :id: gd_req__verification_link_tests_rust
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1],
               std_req__aspice_40__SWE-4-BP4[version==1],
               std_req__aspice_40__SWE-5-BP6[version==1],
               std_req__aspice_40__SWE-6-BP4[version==1]

    For linking Rust tests to requirements **#[record_property]** shall be used:

    A more detailed description of how to link code to requirements looks like is available in the :ref:`verification_template_rust`

.. gd_req:: Multiple derivation techniques in testing
    :id: gd_req__verification_methods_multiple
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1],
               std_req__aspice_40__SWE-4-BP4[version==1],
               std_req__aspice_40__SWE-5-BP6[version==1],
               std_req__aspice_40__SWE-6-BP4[version==1]

    It shall be possible to use multiple derivation techniques as one property within a single test case

.. gd_req:: Independence
    :id: gd_req__verification_independence
    :status: valid
    :version: 1
    :tags: done_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__aspice_40__SWE-4-BP4[version==1], std_req__aspice_40__SWE-5-BP6[version==1], std_req__aspice_40__SWE-6-BP4[version==1]

    The approver of a pull request shall differ from the author(s) of the pull request in all pull requests.

.. gd_req:: Verification Reporting
    :id: gd_req__verification_reporting
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_mod_ver_report[version==1]
    :complies:

    The tool automation shall automatically generate the Verification reports.
    These may be independent documents (i.e. not integrated into docs-as-code based repositories).
    The reports shall use :need:`gd_temp__platform_ver_report` and :need:`gd_temp__mod_ver_report`.
    The content of the reports is specified in :need:`wp__verification_platform_ver_report` and :need:`wp__verification_module_ver_report`.
    The execution results of test cases are marked with a clear pass/fail result.

.. gd_req:: Verification Report Archiving
    :id: gd_req__verification_report_archiving
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_mod_ver_report[version==1]
    :complies:

    The tool automation shall automatically archive the Verification reports for releases.
    The reports are generated according to :need:`gd_req__verification_reporting`.

.. gd_req:: Verification Documentation Checks
    :id: gd_req__verification_checks
    :status: valid
    :version: 3
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies:

    The following checks shall be implemented on test metadata:

    - TestType and DerivationTechnique shall be set
    - Description shall not be empty
    - *RequiredForFullyVerifying* shall only be used together with *FullyVerifies*
    - Every test ID listed in *RequiredForFullyVerifying* shall identify an existing test
    - Every listed test shall link to each requirement in the anchor test's *FullyVerifies*, via
      *PartiallyVerifies* or *FullyVerifies*

    The tool automation shall report violations of these *RequiredForFullyVerifying* checks, identifying the field
    and, where applicable, the missing test ID or requirement link.

    The test level is determined by the test's location as configured for the tooling (e.g. per repository and folder),
    so that tests of one level can reside in different repositories (e.g. feature repository or reference integration).
    Verifies links shall use only the allowed types for that level. The following folder structure is the default:

    - ``platform_integration_tests/`` (Platform): ``stkh_req``
    - ``score/tests/`` in the feature repository (Feature) or ``feature_integration_tests/`` in the reference integration repository : ``feat``, ``feat_req``, ``feat_arc_dyn``, ``feat_arc_sta``, ``mod``, ``mod_view_dyn``, ``mod_view_sta``, ``tool_req``
    - ``score/.*/tests/`` (Component): ``comp``, ``comp_req``, ``comp_arc_dyn``, ``comp_arc_sta``, ``real_arc_int``, ``real_arc_int_op``
    - Anything else (Unit): ``comp_req``, ``feat_req`` (units have no requirements of their own, but unit tests can verify component or feature requirements)

    The minimum link coverage shall also be enforced:

    - Platform Integration Tests shall link to at least one stakeholder requirement.
    - If Partially/FullyVerifies are set in a Feature Integration Test, these shall use one or more allowed Feature links.
      At least one link is required; requirements and architecture links are equally allowed, and either or both may be used.
    - If Partially/FullyVerifies are set in a Component Integration Test, these shall use one or more allowed Component links.
    - If Partially/FullyVerifies are set in a Unit Test, these shall use one or more allowed Unit links.

.. gd_req:: Verification Link Status Check
    :id: gd_req__verification_link_status
    :status: valid
    :version: 1
    :tags: prio_2_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies: std_req__iso26262__support_6432[version==1]

    It shall be checked that every test with PartiallyVerifies or FullyVerifies links to at least one
    valid requirement or architectural element (status == valid). This applies to all tests,
    independent of whether they are executed or skipped.

    A finding of this check shall fail the documentation build. Additional links to invalid
    requirements or architectural elements shall be reported as a warning.

    Note: A test which only verifies invalid requirements or architectural elements provides no
    verification evidence and is either obsolete or has to be linked to the successor.
    If a requirement is withdrawn (status invalid), the test links to it are removed or redirected in
    the same pull request (see :need:`gd_req__req_invalidation`). If a requirement is only replaced
    from a release onwards (valid_until), it stays valid and the test links stay, as the test is still
    evidence for the earlier releases. They are removed together with the requirement when it is
    deleted from the main branch (see :need:`gd_req__req_release_scope`). Skipped tests do not count
    towards coverage (see :need:`gd_guidl__verification_guide`).

.. gd_req:: Verification Documentation Checks Extended
    :id: gd_req__verification_checks_extended
    :status: valid
    :version: 1
    :tags: verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies:

    The following checks shall be implemented on test metadata:

    - If TestType is set to requirements-based then PartiallyVerifies or FullyVerifies shall contain a link to at least one requirement
    - If TestType is set to interface-test then PartiallyVerifies or FullyVerifies shall contain a link to at least one interface

.. gd_req:: Fully Verified Requirement Verdict
    :id: gd_req__verification_fully_verified
    :status: valid
    :version: 1
    :tags: prio_1_automation, verification
    :satisfies: wf__verification_req_test_coverage[version==2]
    :complies: std_req__iso26262__support_6433[version==1],
               std_req__iso26262__software_1044[version==1],
               std_req__aspice_40__iic-13-51[version==1]

    At every build, the tool automation shall derive whether each requirement is fully verified, including
    those with no *FullyVerifies* link (to detect also potential removal of linked test cases).
    It shall also derive the verdict for every other element linked via *FullyVerifies*.
    Each *FullyVerifies* link represents a full coverage claim for the linked element.
    Its test set consists of the declaring test and any tests listed in *RequiredForFullyVerifying*.

    An element is fully verified only if it has at least one full coverage claim and every claim meets the following conditions:

    - the anchor test and all tests listed in its *RequiredForFullyVerifying* exist
    - AND the claim passes the *RequiredForFullyVerifying* checks in :need:`gd_req__verification_checks`
    - AND the anchor is valid for the current version of the element, i.e. neither the declaring test
      nor a required test is suspicious (see :need:`gd_req__req_suspicious`)
    - AND the declaring test and every required test have the execution result *passed*.

    The derived verdict shall be used to set the requirement attribute defined in
    :need:`gd_req__req_attr_test_covered` to *YES* if the requirement is fully verified and to *NO* otherwise.
    Without a FullyVerifies declaration, it shall be set to *NO*, including after the final declaration is removed.
    No manual update of the attribute shall be required. An invalid declaration shall not result in
    *testcovered=YES* for any requirement declared by it.
    A failed, skipped or not executed test in any declared set results in *testcovered=NO*, even if another
    declared set passes. The declarations still record the intended complete test sets (skipped and not executed
    tests are additionally handled according to :need:`gd_guidl__verification_guide`).

.. gd_req:: Verification of External Components AoUs
    :id: gd_req__verification_external_aou
    :status: valid
    :version: 1
    :tags: prio_2_automation, verification
    :satisfies: wf__verification_comp_int_test[version==1], wf__verification_feat_int_test[version==1]
    :complies:

    External components AoUs shall be verified by integration tests or static analysis tooling.

    Note1: These external components AoU need to be checked generally for the complete platform, so we create a process automation requirement for this.

    Note2: One example would be the checking if safety components are only using "safe" functions of the operating system.

.. gd_req:: Static Code Analysis Classification
    :id: gd_req__verification_sca_classification
    :status: valid
    :version: 1
    :tags: prio_2_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies:

    Static code analysis findings shall be classified according to the following categories:

    - Critical
    - High
    - Medium
    - Low

    The actual classification shall be either provided by the tool as a suggestion or defined manually by :need:`rl__quality_manager` together with :need:`rl__committer`.

    Alternative rating like class A, B, C, D or 1, 2, 3, 4 can be used as well, but the principle mapping to the above categories shall be preserved and documented.

.. gd_req:: CI reference integration execution
    :id: gd_req__verification_ci_reference_execution
    :status: valid
    :version: 1
    :tags: prio_2_automation, verification
    :satisfies: wf__verification_unit_test[version==1],
                wf__verification_comp_int_test[version==1],
                wf__verification_feat_int_test[version==1],
                wf__verification_platform_int_test[version==1]
    :complies:

    The CI reference integration execution shall be triggered on regular basis to guarantee the inter-operation of all integrated components
    when a new component is added to the system or an existing component is updated via a PR.

    **TODO: Align this to the ongoing work in `PR #190 <https://github.com/eclipse-score/reference_integration/pull/190>`_ which reworks the CI reference integration execution.**

.. needextend:: "c.this_doc()"
   :+tags: verification
