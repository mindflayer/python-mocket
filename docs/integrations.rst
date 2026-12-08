Client integrations
===================

Asyncio and HTTPX
-----------------

Use ``async_mocketize`` for an asynchronous test:

.. code-block:: python

    import httpx
    import pytest

    from mocket import async_mocketize
    from mocket.mocks.mockhttp import Entry


    @pytest.mark.asyncio
    @async_mocketize
    async def test_async_httpx():
        Entry.single_register(
            Entry.GET,
            "https://api.example.com/health",
            body='{"status": "ok"}',
            headers={"content-type": "application/json"},
        )

        async with httpx.AsyncClient() as client:
            response = await client.get("https://api.example.com/health")

        assert response.json() == {"status": "ok"}

``async_mocketize`` accepts the same strict-mode and recording options as
``mocketize``. ``Mocketizer`` is also an asynchronous context manager.

aiohttp
-------

For HTTPS requests with ``aiohttp``, use ``MocketTCPConnector`` so the client
uses Mocket's SSL context:

.. code-block:: python

    import aiohttp
    import pytest

    from mocket import async_mocketize
    from mocket.mocks.mockhttp import Entry
    from mocket.plugins.aiohttp_connector import MocketTCPConnector


    @pytest.mark.asyncio
    @async_mocketize
    async def test_aiohttp():
        url = "https://api.example.com/"
        Entry.single_register(Entry.GET, url, body="mock response")

        async with aiohttp.ClientSession(
            connector=MocketTCPConnector(),
        ) as session:
            async with session.get(url) as response:
                assert response.status == 200
                assert await response.text() == "mock response"

Some asyncio clients construct ``SSLContext`` objects at import time. Importing
such a client while Mocket is active is an alternative; the custom connector
is useful when that is inconvenient.

Redis
-----

Mocket includes a small Redis/RESP example to demonstrate that its socket
mocking framework can handle a non-HTTP protocol. It matches explicitly
registered commands and returns the configured responses; it is not a
general-purpose Redis mock and does not aim to reproduce Redis behavior. Use a
real Redis server or a Redis-specific test tool when your tests need realistic
Redis semantics.

For protocol demonstration purposes, expected commands and responses can be
registered using ``mocket.mockredis.Entry``:

.. code-block:: python

    import redis

    from mocket import mocketize
    from mocket.mockredis import Entry, OK


    @mocketize
    def test_redis():
        Entry.register_response("CLIENT SETINFO LIB-NAME redis-py", OK)
        Entry.register_response(
            f"CLIENT SETINFO LIB-VER {redis.__version__}", OK
        )
        Entry.register_response("GET user:42", "Ada")
        Entry.register_responses("INCRBY counter 1", (1, 2, 3))

        client = redis.Redis()
        assert client.get("user:42") == b"Ada"
        assert client.incrby("counter", 1) == 1
        assert client.incrby("counter", 1) == 2

``Entry.register_response(command, response, addr=None)`` registers one
command-response pair; ``Entry.register_responses(command, responses,
addr=None)`` registers a response sequence for that exact command. When
``addr`` is omitted, the target address is ``("localhost", 6379)``. The supported
response value conversions are conveniences for this example, not a guarantee
of Redis-compatible behavior.

HTTPretty compatibility
-----------------------

Mocket includes a compatibility layer for many HTTPretty use cases:

.. code-block:: python

    import requests

    from mocket.plugins.httpretty import httpretty, httprettified

    @httprettified
    def test_http():
        httpretty.register_uri(
            httpretty.GET,
            "http://example.com/",
            body="mock response",
        )
        response = requests.get("http://example.com/")
        assert response.text == "mock response"

Two differences to note:

- Mocket uses ``can_handle_fun`` for custom URL matching rather than regular
  expression URLs.
- To simulate an error, register an exception instead of using a response-body
  callback.

pook
----

Install the optional pook integration::

    python -m pip install "mocket[pook]"

Then configure Mocket as pook's engine:

.. code-block:: python

    import pook
    import requests

    from mocket.plugins.pook_mock_engine import MocketEngine

    pook.set_mock_engine(MocketEngine)

    @pook.on
    def test_pook():
        mock = pook.get(
            "http://example.com/api",
            reply=404,
            response_json={"error": "not found"},
        )
        mock.persist()

        response = requests.get("http://example.com/api")
        assert response.status_code == 404
        assert response.json() == {"error": "not found"}
        assert mock.calls == 1
