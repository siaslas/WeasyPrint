**The Awesome Document Factory**

WeasyPrint is a smart solution helping web developers to create PDF
documents. It turns simple HTML pages into gorgeous statistical reports,
invoices, tickets…

From a technical point of view, WeasyPrint is a visual rendering engine for
HTML and CSS that can export to PDF. It aims to support web standards for
printing. WeasyPrint is free software made available under a BSD license.

It is based on various libraries but *not* on a full rendering engine like
WebKit or Gecko. The CSS layout engine is written in Python, designed for
pagination, and meant to be easy to hack on.

* Free software: BSD license
* For Python 3.9+, tested on CPython and PyPy
* Documentation: https://doc.courtbouillon.org/weasyprint
* Examples: https://weasyprint.org/#samples
* Changelog: https://github.com/Kozea/WeasyPrint/releases
* Code, issues, tests: https://github.com/Kozea/WeasyPrint
* Code of conduct: https://www.courtbouillon.org/code-of-conduct
* Professional support: https://www.courtbouillon.org
* Donation: https://opencollective.com/courtbouillon

WeasyPrint has been created and developed by Kozea (https://kozea.fr/).
Professional support, maintenance and community management is provided by
CourtBouillon (https://www.courtbouillon.org/).

Copyrights are retained by their contributors, no copyright assignment is
required to contribute to WeasyPrint. Unless explicitly stated otherwise, any
contribution intentionally submitted for inclusion is licensed under the BSD
3-clause license, without any additional terms or conditions. For full
authorship information, see the version control history.

Working with this checkout
==========================

This checkout is hosted at ``siaslas/WeasyPrint``; upstream authorship and
resources are credited above. Requires Python 3.9+ and native Pango 1.44+
libraries. See ``docs/first_steps.rst`` for platform-specific native setup.

Install this source tree in an isolated environment::

  git clone https://github.com/siaslas/WeasyPrint.git
  cd WeasyPrint
  python3 -m venv .venv
  source .venv/bin/activate
  python -m pip install .
  weasyprint --info

On Windows, activate with ``.venv\Scripts\Activate.ps1`` in PowerShell.
Python packages alone do not install all native rendering libraries.

Convert a local HTML document to PDF::

  weasyprint input.html output.pdf

Or use the Python API::

  from weasyprint import HTML
  HTML(filename="input.html").write_pdf("output.pdf")

For development, install the test extra and run the existing suite::

  python -m pip install -e '.[test]'
  python -m pytest

Fonts and native libraries can affect rendering tests. Read
``docs/contribute.rst`` for the full contributor workflow.
