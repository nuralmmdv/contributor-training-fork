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

Training_Module Release Note
============================

.. note:: Document header

.. document:: Training_Module Release Note
   :id: doc__training_module_release_note
   :status: valid
   :version: 1
   :safety: ASIL_B
   :security: NO
   :realizes: wp__module_sw_release_note

.. attention::
    The above directive must be updated according to your Module.

    - Modify ``Your Module Name`` to be your Module Name
    - Modify ``id`` to be your Module Name in lower snake case preceded by ``doc__`` and followed by ``_release_note``
    - Adjust ``status`` to be ``valid``
    - Adjust ``safety`` and ``tags`` according to your needs



| **Module Name:** Training_Module
| **Release Tag:** v0.1.0
| **Origin Release Tag:** none (first release)
| **Release Date:** 2026-11-02


Overview
^^^^^^^^

This document provides an overview of the changes, improvements, and bug fixes included in the software module release version v0.1.0
as compared to the module's origin release (which is usually the previous release).

Disclaimer
----------

This release note does not "release for production", as it does not come with a safety argumentation and a performed safety assessment.
The work products compiled in the safety package are created with care according to a process satisfying standards, but the project,
being a non-profit and open source organization, can not take over any liability for its content.

Changes to the Module
^^^^^^^^^^^^^^^^^^^^^

New Features
------------

- **Training_Module:** First release with the example component ``score/component_example``.

Improvements
------------

- None (first release).

Bug Fixes
---------

- None (first release).

Other changes by Label
----------------------

- None (first release).

Compatibility
^^^^^^^^^^^^^

- **Dependencies:** Bazel 8.8.2, score_docs_as_code 8.4.0, score_process_description 2.1.2 (see ``MODULE.bazel``).

Performed Verification
^^^^^^^^^^^^^^^^^^^^^^

This release note is based on the verification as documented in module verification report
:need:`doc__module_name_verification_report`.

Known Issues
------------

The following issues are known for this release and will be addressed in v0.2.0:

- **Issue 1:** A missed cycle is not reported separately; the consumer detects it by its own timeout, see ``score/component_example``. No safety impact.
- **Issue 2:** The component example has no integration test on target hardware yet. No safety impact, because the module is not released for production.

Known Vulnerabilities
---------------------

	- None known for this release.

Upgrade Instructions
^^^^^^^^^^^^^^^^^^^^

No upgrade steps: this is the first release.

For any questions or support, please contact the *Project lead* or raise an issue/discussion.
