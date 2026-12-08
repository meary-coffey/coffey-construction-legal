# Third-Party Software Licenses

Open-source components used by FieldLog (`meary-coffey/cc-fieldlog`). Regenerated automatically by the biweekly
legal review and after every merge that changes dependencies. Do not edit by hand.

## Production — deployed with FieldLog

Installed in the production app (from `requirements.lock.txt` / npm production dependencies). These are the components FieldLog actually runs and ships.

| Component | Version | Ecosystem | License |
|---|---|---|---|
| alembic | 1.20.1 | python | MIT |
| annotated-types | 0.8.0 | python | MIT |
| anthropic | 2.13.0 | python | Apache Software License; Apache-2.0 |
| anyio | 4.16.0 | python | MIT |
| bcrypt | 5.0.0 | python | Apache Software License; Apache-2.0 |
| blinker | 1.9.0 | python | MIT License |
| certifi | 2026.11.20 | python | MPL-2.0; Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.1.1 | python | MIT-0 |
| charset-normalizer | 3.5.3 | python | MIT |
| click | 8.5.1 | python | BSD-3-Clause |
| cryptography | 50.0.2 | python | Apache-2.0 OR BSD-3-Clause |
| docstring_parser | 0.18.0 | python | MIT; MIT License |
| Flask | 3.1.3 | python | BSD-3-Clause |
| flask-cors | 6.0.5 | python | MIT |
| google-api-core | 2.44.0 | python | Apache 2.0; Apache Software License |
| google-api-python-client | 2.202.0 | python | Apache 2.0; Apache Software License |
| google-auth | 2.63.1 | python | Apache 2.0; Apache Software License |
| google-auth-httplib2 | 0.4.4 | python | Apache 2.0; Apache Software License |
| google-auth-oauthlib | 1.5.0 | python | Apache 2.0; Apache Software License |
| googleapis-common-protos | 1.76.0 | python | Apache-2.0 |
| gunicorn | 27.0.1 | python | MIT |
| h11 | 0.16.0 | python | MIT; MIT License |
| httpcore | 1.0.9 | python | BSD-3-Clause |
| httpcore2 | 2.16.2 | python | BSD-3-Clause |
| httplib2 | 0.32.1 | python | MIT; MIT License |
| httpx | 0.28.1 | python | BSD License; BSD-3-Clause |
| httpx2 | 2.16.2 | python | BSD-3-Clause |
| idna | 3.20 | python | BSD-3-Clause |
| itsdangerous | 2.2.0 | python | BSD License |
| Jinja2 | 3.1.6 | python | BSD License |
| jiter | 0.17.0 | python | MIT |
| Mako | 1.4.3 | python | MIT |
| MarkupSafe | 3.0.4 | python | BSD-3-Clause |
| oauthlib | 4.0.1 | python | BSD-3-Clause |
| openai | 3.58.0 | python | Apache-2.0 |
| opentelemetry-api | 1.45.2 | python | Apache-2.0 |
| pillow | 13.0.0 | python | MIT-CMU |
| proto-plus | 1.29.0 | python | Apache 2.0; Apache Software License |
| protobuf | 7.36.2 | python | 3-Clause BSD License |
| psycopg2-binary | 2.9.13 | python | GNU Library or Lesser General Public License (LGPL); LGPL with exceptions |
| pyasn1 | 0.6.5 | python | BSD-2-Clause |
| pyasn1_modules | 0.4.2 | python | BSD; BSD License |
| pycparser | 3.12 | python | BSD-3-Clause |
| pydantic | 2.14.4 | python | MIT |
| pydantic_core | 2.50.5 | python | MIT |
| PyJWT | 2.15.1 | python | MIT |
| pyparsing | 3.3.3 | python | MIT |
| reportlab | 5.1.0 | python | BSD License; BSD license (see license.txt for details), Copyright (c) 2000-2025, ReportLab Inc. |
| requests | 2.34.2 | python | Apache Software License; Apache-2.0 |
| requests-oauthlib | 2.0.0 | python | BSD License; ISC |
| sniffio | 1.3.1 | python | Apache Software License; MIT License; MIT OR Apache-2.0 |
| SQLAlchemy | 2.1.9 | python | MIT |
| truststore | 0.10.5 | python | MIT |
| typing_extensions | 4.16.0 | python | PSF-2.0 |
| typing-inspection | 0.4.5 | python | MIT |
| uritemplate | 4.2.0 | python | BSD 3-Clause OR Apache-2.0 |
| urllib3 | 2.8.0 | python | MIT |
| Werkzeug | 3.1.9 | python | BSD-3-Clause |

## Development and test tools — not deployed

Used only to run tests and audits on developer machines and in CI (from `requirements-dev.lock.txt`, minus anything already listed above). Never deployed.

| Component | Version | Ecosystem | License |
|---|---|---|---|
| boolean.py | 5.0 | python | BSD-2-Clause |
| CacheControl | 0.14.4 | python | Apache-2.0 |
| cyclonedx-python-lib | 11.12.0 | python | Apache Software License; Apache-2.0 |
| defusedxml | 0.7.1 | python | PSFL; Python Software Foundation License |
| filelock | 4.3.1 | python | MIT |
| iniconfig | 2.3.1 | python | MIT |
| license-expression | 30.4.4 | python | Apache-2.0 |
| markdown-it-py | 4.3.0 | python | MIT License |
| mdurl | 0.1.2 | python | MIT License |
| msgpack | 1.2.4 | python | Apache-2.0 |
| packageurl-python | 0.17.6 | python | MIT; MIT License |
| packaging | 26.4 | python | Apache-2.0 OR BSD-2-Clause |
| pip_api | 0.0.35 | python | Apache License                         Version 2.0, January 2004                      https://www.apache.org/licenses/  TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION  1. Definitions.     "License" shall mean the terms and conditions for use, reproduction,    and distribution as defined by Sections 1 through 9 of this document.     "Licensor" shall mean the copyright owner or entity authorized by    the copyright owner that is granting the License.     "Legal Entity" shall mean the union of the acting entity and all    other entities that control, are controlled by, or are under common    control with that entity. For the purposes of this definition,    "control" means (i) the power, direct or indirect, to cause the    direction or management of such entity, whether by contract or    otherwise, or (ii) ownership of fifty percent (50%) or more of the    outstanding shares, or (iii) beneficial ownership of such entity.     "You" (or "Your") shall mean an individual or Legal Entity    exercising permissions granted by this License.     "Source" form shall mean the preferred form for making modifications,    including but not limited to software source code, documentation    source, and configuration files.     "Object" form shall mean any form resulting from mechanical    transformation or translation of a Source form, including but    not limited to compiled object code, generated documentation,    and conversions to other media types.     "Work" shall mean the work of authorship, whether in Source or    Object form, made available under the License, as indicated by a    copyright notice that is included in or attached to the work    (an example is provided in the Appendix below).     "Derivative Works" shall mean any work, whether in Source or Object    form, that is based on (or derived from) the Work and for which the    editorial revisions, annotations, elaborations, or other modifications    represent, as a whole, an original work of authorship. For the purposes    of this License, Derivative Works shall not include works that remain    separable from, or merely link (or bind by name) to the interfaces of,    the Work and Derivative Works thereof.     "Contribution" shall mean any work of authorship, including    the original version of the Work and any modifications or additions    to that Work or Derivative Works thereof, that is intentionally    submitted to Licensor for inclusion in the Work by the copyright owner    or by an individual or Legal Entity authorized to submit on behalf of    the copyright owner. For the purposes of this definition, "submitted"    means any form of electronic, verbal, or written communication sent    to the Licensor or its representatives, including but not limited to    communication on electronic mailing lists, source code control systems,    and issue tracking systems that are managed by, or on behalf of, the    Licensor for the purpose of discussing and improving the Work, but    excluding communication that is conspicuously marked or otherwise    designated in writing by the copyright owner as "Not a Contribution."     "Contributor" shall mean Licensor and any individual or Legal Entity    on behalf of whom a Contribution has been received by Licensor and    subsequently incorporated within the Work.  2. Grant of Copyright License. Subject to the terms and conditions of    this License, each Contributor hereby grants to You a perpetual,    worldwide, non-exclusive, no-charge, royalty-free, irrevocable    copyright license to reproduce, prepare Derivative Works of,    publicly display, publicly perform, sublicense, and distribute the    Work and such Derivative Works in Source or Object form.  3. Grant of Patent License. Subject to the terms and conditions of    this License, each Contributor hereby grants to You a perpetual,    worldwide, non-exclusive, no-charge, royalty-free, irrevocable    (except as stated in this section) patent license to make, have made,    use, offer to sell, sell, import, and otherwise transfer the Work,    where such license applies only to those patent claims licensable    by such Contributor that are necessarily infringed by their    Contribution(s) alone or by combination of their Contribution(s)    with the Work to which such Contribution(s) was submitted. If You    institute patent litigation against any entity (including a    cross-claim or counterclaim in a lawsuit) alleging that the Work    or a Contribution incorporated within the Work constitutes direct    or contributory patent infringement, then any patent licenses    granted to You under this License for that Work shall terminate    as of the date such litigation is filed.  4. Redistribution. You may reproduce and distribute copies of the    Work or Derivative Works thereof in any medium, with or without    modifications, and in Source or Object form, provided that You    meet the following conditions:     (a) You must give any other recipients of the Work or        Derivative Works a copy of this License; and     (b) You must cause any modified files to carry prominent notices        stating that You changed the files; and     (c) You must retain, in the Source form of any Derivative Works        that You distribute, all copyright, patent, trademark, and        attribution notices from the Source form of the Work,        excluding those notices that do not pertain to any part of        the Derivative Works; and     (d) If the Work includes a "NOTICE" text file as part of its        distribution, then any Derivative Works that You distribute must        include a readable copy of the attribution notices contained        within such NOTICE file, excluding those notices that do not        pertain to any part of the Derivative Works, in at least one        of the following places: within a NOTICE text file distributed        as part of the Derivative Works; within the Source form or        documentation, if provided along with the Derivative Works; or,        within a display generated by the Derivative Works, if and        wherever such third-party notices normally appear. The contents        of the NOTICE file are for informational purposes only and        do not modify the License. You may add Your own attribution        notices within Derivative Works that You distribute, alongside        or as an addendum to the NOTICE text from the Work, provided        that such additional attribution notices cannot be construed        as modifying the License.     You may add Your own copyright statement to Your modifications and    may provide additional or different license terms and conditions    for use, reproduction, or distribution of Your modifications, or    for any such Derivative Works as a whole, provided Your use,    reproduction, and distribution of the Work otherwise complies with    the conditions stated in this License.  5. Submission of Contributions. Unless You explicitly state otherwise,    any Contribution intentionally submitted for inclusion in the Work    by You to the Licensor shall be under the terms and conditions of    this License, without any additional terms or conditions.    Notwithstanding the above, nothing herein shall supersede or modify    the terms of any separate license agreement you may have executed    with Licensor regarding such Contributions.  6. Trademarks. This License does not grant permission to use the trade    names, trademarks, service marks, or product names of the Licensor,    except as required for reasonable and customary use in describing the    origin of the Work and reproducing the content of the NOTICE file.  7. Disclaimer of Warranty. Unless required by applicable law or    agreed to in writing, Licensor provides the Work (and each    Contributor provides its Contributions) on an "AS IS" BASIS,    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or    implied, including, without limitation, any warranties or conditions    of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A    PARTICULAR PURPOSE. You are solely responsible for determining the    appropriateness of using or redistributing the Work and assume any    risks associated with Your exercise of permissions under this License.  8. Limitation of Liability. In no event and under no legal theory,    whether in tort (including negligence), contract, or otherwise,    unless required by applicable law (such as deliberate and grossly    negligent acts) or agreed to in writing, shall any Contributor be    liable to You for damages, including any direct, indirect, special,    incidental, or consequential damages of any character arising as a    result of this License or out of the use or inability to use the    Work (including but not limited to damages for loss of goodwill,    work stoppage, computer failure or malfunction, or any and all    other commercial damages or losses), even if such Contributor    has been advised of the possibility of such damages.  9. Accepting Warranty or Additional Liability. While redistributing    the Work or Derivative Works thereof, You may choose to offer,    and charge a fee for, acceptance of support, warranty, indemnity,    or other liability obligations and/or rights consistent with this    License. However, in accepting such obligations, You may act only    on Your own behalf and on Your sole responsibility, not on behalf    of any other Contributor, and only if You agree to indemnify,    defend, and hold each Contributor harmless for any liability    incurred by, or claims asserted against, such Contributor by reason    of your accepting any such warranty or additional liability. ; Apache Software License |
| pip_audit | 2.10.1 | python | Apache Software License |
| pip-requirements-parser | 32.0.1 | python | MIT |
| platformdirs | 4.14.8 | python | MIT |
| pluggy | 1.7.0 | python | MIT; MIT License |
| py-serializable | 2.2.0 | python | Apache Software License; Apache-2.0 |
| Pygments | 2.21.0 | python | BSD-2-Clause |
| pypdf | 6.21.4 | python | BSD-3-Clause |
| pytest | 9.2.0 | python | MIT |
| rich | 15.0.0 | python | MIT; MIT License |
| sortedcontainers | 2.4.0 | python | Apache 2.0; Apache Software License |
| tomli | 2.5.0 | python | MIT |
| tomli_w | 1.2.0 | python | MIT License |
