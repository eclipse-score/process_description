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


Platform Security Analysis
==========================

.. document:: Platform Security Analysis
   :id: doc__platform_security_analysis
   :status: draft
   :version: 1
   :safety: ASIL_B
   :security: YES
   :realizes: wp__platform_security_analysis[version==1]
   :tags: template


.. ..  attention::
..     The above directive must be updated according to your Platform.

..     - Modify ``Your Platform Name`` to be your Platform Name
..     - Modify ``id`` to be your Platform Name in lower snake case preceded by ``doc__`` and followed by ``_security_analysis_fdr``
..     - Adjust ``status`` to be ``valid``
..     - Adjust ``safety``, ``security`` and ``tags`` according to your needs


Purpose
------------------
The purpose of this Security Analysis is to document the results of the platform security analysis.



Platform Security Analysis
--------------------------
The following deliverables are the outcome of a security analysis on the platform.

#. Identification of threats and mitigations, with the assets, attack paths and attack feasibility of each threat scenario (see :need:`gd_guidl__security_analysis`)
#. Stakeholder security requirements definition
#. Security assumptions definition

Threat Scenarios and Attack Feasibility
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Each attack path has its own row with its own attack feasibility rating and rationale. A threat scenario with
several attack paths has several rows.

.. ..  attention::
..     Add the actual threats and mitigations as examples from the platform security analysis of the middleware.

.. list-table:: Threat Scenarios and Attack Feasibility
        :header-rows: 1

        * - Id
          - Threat scenario
          - Asset and cybersecurity property
          - Attack path
          - Attack feasibility rating
          - Rationale for the attack feasibility rating
          - Mitigation (security requirement) or assumption of use
          - Argument: why the mitigation is sufficient, or how it is improved

        * - 1
          - Eg: A backend attacker performs MiTM between the OEM cloud and the platform component.
          - <asset, confidentiality / integrity / availability>
          - <attack path that realizes the threat scenario>
          - <high / medium / low / very low>
          - <Rationale for the attack feasibility rating>
          - Eg: End to end TLS between the platform component and the OEM cloud service mitigates the MiTM attacks.
          - <Argument why the mitigation is sufficient, or how it is improved>

        * - 2
          - Eg: Unauthorized access to the onboard diagnostic stack from external interfaces.
          - <asset, confidentiality / integrity / availability>
          - <attack path that realizes the threat scenario>
          - <high / medium / low / very low>
          - <Rationale for the attack feasibility rating>
          - Eg: Authentication and authorization mechanisms such as usage of tokens prevents such unauthorized access.
          - <Argument why the mitigation is sufficient, or how it is improved>

        * - 3
          - Eg: Static configuration files are manipulated by an inside attacker.
          - <asset, confidentiality / integrity / availability>
          - <attack path that realizes the threat scenario>
          - <high / medium / low / very low>
          - <Rationale for the attack feasibility rating>
          - Eg: OS specific access control mechanisms and least privilege principle prevents such unauthorized manipulation.
          - <Argument why the mitigation is sufficient, or how it is improved>



Stakeholder Security Requirements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. list-table:: Stakeholder Security Requirements
        :header-rows: 1

        * - Id
          - Security Requirement
          - Comment/Remark

        * - 1
          - Eg: The platform shall use end to end mutual TLS and 2 factor authentication for communication between components and OEM cloud services.
          - <Rationale for the requirement>

        * - 2
          - Eg: Tokens shall be used for authorizing access to the onboard diagnostic APIs.
          - <Rationale for the requirement>

        * - 3
          - Eg: OS specific DAC (discretionary access control) and MAC (mandatory access control) shall be used for restricting access to assets such as configuration files.
          - <Rationale for the requirement>

Security Assumptions
~~~~~~~~~~~~~~~~~~~~
The assumptions of use shall be documented under :need:`wp__platform_security_manual`.
