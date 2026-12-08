Getting started
===============

Installation
------------

Install Mocket with pip::

    python -m pip install mocket

For faster hashing of recorded requests, install the optional speedups::

    python -m pip install "mocket[speedups]"

The package supports Python 3.8 and newer. Optional clients used in examples
below (such as ``requests``, ``pytest``, and ``aiohttp``) are not all installed
as Mocket dependencies; install the clients your project uses.

Your first mock
---------------

Use ``mocketize`` to enable socket mocking for a test. Register an entry before
making the request:

.. code-block:: python

    import requests
    from mocket import mocketize
    from mocket.mocks.mockhttp import Entry


    @mocketize
    def test_api():
        Entry.single_register(
            Entry.GET,
            "https://api.example.com/users/42",
            status=200,
            body='{"id": 42, "name": "Ada"}',
            headers={"content-type": "application/json"},
        )

        response = requests.get("https://api.example.com/users/42")

        assert response.status_code == 200
        assert response.json()["name"] == "Ada"

The decorator enables Mocket for the test and resets registered entries and
collected requests when the test exits.

Context manager
---------------

Use ``Mocketizer`` when you need to enable Mocket around a block of code:

.. code-block:: python

    from mocket import Mocketizer
    from mocket.mocks.mockhttp import Entry


    with Mocketizer():
        Entry.single_register(Entry.GET, "http://example.com/", body="ok")
        # Make the request while Mocketizer is active.

For asynchronous tests, use ``async_mocketize`` or ``async with
Mocketizer()``. See the `client integrations <integrations.rst>`_ guide.

Imports and lifecycle
---------------------

Register entries after Mocket is enabled and before the client makes a
connection. Some clients create SSL contexts when imported; if HTTPS mocking
does not work, import that client while Mocket is active or use the integration
specific connector described in the `integration guide <integrations.rst>`_
guide.
