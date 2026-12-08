================
mocket /ˈmɔ.kɛt/
================

.. image:: https://github.com/mindflayer/python-mocket/actions/workflows/main.yml/badge.svg?branch=main
    :target: https://github.com/mindflayer/python-mocket/actions?query=workflow%3A%22Mocket%27s+CI%22

.. image:: https://codecov.io/github/mindflayer/python-mocket/graph/badge.svg?token=htRySebRBt
    :target: https://codecov.io/github/mindflayer/python-mocket

.. image:: https://app.codacy.com/project/badge/Grade/6327640518ce42adaf59368217028f14
    :target: https://www.codacy.com/gh/mindflayer/python-mocket/dashboard

.. image:: https://img.shields.io/pypi/dm/mocket
    :target: https://pypistats.org/packages/mocket

.. image:: https://deepwiki.com/badge.svg
    :target: https://deepwiki.com/mindflayer/python-mocket

.. image:: https://raw.githubusercontent.com/mindflayer/python-mocket/main/mocket.png
   :height: 256px
   :width: 256px
   :alt: Mocket logo
   :align: center

A socket mock framework
-----------------------
For all kinds of socket *animals*, web clients included, with gevent, asyncio,
and SSL support.

Mocket is a Python framework for testing clients that communicate over sockets.
Use it as a low-level framework to build protocol mocks, or use its ready-made
HTTP/HTTPS mock. The small Redis example demonstrates how Mocket can mock a
binary socket protocol; it is not intended as a general-purpose Redis mock.
Mocket works by patching Python's ``socket`` and ``ssl`` modules while a test
or context is active.

Installation
============

Install with pip::

    python -m pip install mocket

Quick example
=============

.. code-block:: python

    import requests
    from mocket import mocketize
    from mocket.mocks.mockhttp import Entry


    @mocketize
    def test_api():
        Entry.single_register(
            Entry.GET,
            "https://api.example.com/health",
            body='{"status": "ok"}',
            headers={"content-type": "application/json"},
        )

        response = requests.get("https://api.example.com/health")
        assert response.json() == {"status": "ok"}

Documentation
=============

The full user guide is in the `documentation directory
<docs/index.rst>`_. Start with the `getting started guide
<docs/getting-started.rst>`_, or browse:

- `HTTP and HTTPS mocking <docs/http-mocking.rst>`_
- `Client integrations <docs/integrations.rst>`_
- `Recording and custom socket mocks <docs/recording-and-sockets.rst>`_

Additional examples and the test suite are available in the
`repository <https://github.com/mindflayer/python-mocket>`_. For a custom mock
walkthrough, see `mocketoy <https://github.com/mindflayer/mocketoy>`_.

Speedups
========

Mocket uses **xxhash** when available instead of ``hashlib.md5`` for recording
request signatures. Install the optional dependency with::

    python -m pip install "mocket[speedups]"

Versioning
==========

Starting from 3.7.0, Mocket's major version follows the same numbering pattern
as Python's and indicates the most recent Python version supported.

The last version compatible with Python 2.7 is 3.9.4. Bug fixes and features
introduced after that release are not backported to Python 2.7.

Issues and contributions
========================

When opening an issue, include a concise failing example. Pull requests are
welcome, especially those that include a regression test.

Mocket is also available from `PyPI <https://pypi.org/project/mocket/>`_ and
various distribution package repositories, including `openSUSE
<https://software.opensuse.org/search?baseproject=ALL&q=mocket>`_,
`NixOS <https://search.nixos.org/packages?query=mocket>`_, `ALT Linux
<https://packages.altlinux.org/en/sisyphus/srpms/python3-module-mocket/>`_,
`NetBSD <https://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/devel/py-mocket/index.html>`_,
and `Arch Linux <https://archlinux.org/packages/extra/any/python-mocket/>`_.
