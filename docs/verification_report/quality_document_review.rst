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

Formal Review of the Quality Documents
======================================

Reviewed documents: :need:`doc__module_name_verification_report` and
:need:`doc__training_module_release_note`.
Checklist: :need:`gd_chklst__review_checklist`, general plan review checklist.
Reviewer: Nural Mammadov, 2026-12-02.

.. list-table::
   :header-rows: 1
   :widths: 10,30,10,30,20

   * - Review Id
     - Acceptance criteria
     - passed
     - Remarks
     - Issue link
   * - PMP_00_00
     - Are the provided templates used?
     - yes
     - Both documents follow the module template at commit 775aad3 (#198).
     -
   * - PMP_00_01
     - Is the document up to date?
     - yes
     - Both describe release v0.1.0.
     -
   * - PMP_00_02
     - If there were changes related to the last release, is related planning available?
     - yes
     - First release; there is no previous release to compare with.
     -
   * - PMP_00_03
     - Is the status of the issues according to the document?
     - yes
     - The coverage target finding is closed; the two known issues are listed in the release note.
     - #50
   * - PMP_00_04
     - Are there any open issues related to the last release?
     - yes
     - None open; this is the first release.
     -
   * - PMP_00_05
     - Do all documents have the status "valid"?
     - no
     - Only these two documents are valid; the other module and feature documents are still
       draft. Open point: owner Quality Manager, trigger before the v0.1.0 tag is created.
     - #53
