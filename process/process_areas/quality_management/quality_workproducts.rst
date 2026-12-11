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

Quality Management Work Products
################################

.. workproduct:: Quality Management Plan
   :id: wp__qms_plan
   :status: valid
   :version: 1
   :tags: doc_lifecycle_model_2
   :complies: std_wp__iso26262__management_553[version==1], std_req__aspice_40__iic-18-07[version==1], std_req__aspice_40__iic-18-52[version==1]

   | Quality Management Plan to define the quality aspects like:
   | * Quality strategy
   | * Description of independencies and objective assurance
   | * Quality assurance activities
   | * Role definitions
   | * Quality Goals
   | * Schedules
   | * Quality trainings

.. workproduct:: Quality report
   :id: wp__qms_report
   :status: valid
   :version: 1
   :tags: doc_lifecycle_model_2
   :complies: std_req__aspice_40__iic-13-19[version==1]

   | The quality report summarizes the results of the quality related activities

.. workproduct:: Process Improvement Report
   :id: wp__process_impr_report
   :status: valid
   :version: 1
   :tags: doc_lifecycle_model_2
   :complies: std_req__aspice_40__iic-07-04[version==1], std_req__aspice_40__iic-15-13[version==1]

   | Process Improvement Report that describes the improvement with description of:
   | * Description of used methods, assumptions, involved persons, etc.
   | * Scope of improvement
   | * Estimations regarding impact and time
   | * Commitment on the improvement
   | * Description of the improvement incl. goals and prioritisation
   | * Measures to validate the effectiveness of the improvement

.. workproduct:: Platform Process Audit Report
   :id: wp__platform_process_audit_report
   :status: valid
   :version: 1
   :tags: doc_lifecycle_model_2
   :complies: std_req__aspice_40__iic-15-13[version==1], std_req__aspice_40__iic-13-18[version==1]

   | Result of the :need:`wf__exe_pltprocess_audit` for one platform release, with description of:
   | * Purpose, audited baseline and audit type (full audit, or delta audit with the previous report it builds on)
   | * Audit criteria, method and the evidence used, with its source and date
   | * Scope, assumptions and limitations
   | * Result per audited process area and per quality goal of the :need:`wp__qms_plan`
   | * Findings, each with its issue in the :need:`wp__issue_track_system`
   | * Status of the findings of the previous report
   | * Overall result and its consequence for the release
   |
   | Its findings are the input for the improvements documented in the :need:`wp__process_impr_report`.


.. workproduct:: Training path
   :id: wp__training_path
   :status: valid
   :version: 1
   :tags: doc_lifecycle_model_2
   :complies: std_wp__iso26262__management_552[version==1], std_req__aspice_40__iic-06-04[version==1], std_req__aspice_40__iic-10-51[version==1]

   | Trainings shall give dedicated information how to apply the processes and work products in the project.

.. needextend:: "c.this_doc()"
   :+tags: quality_management
