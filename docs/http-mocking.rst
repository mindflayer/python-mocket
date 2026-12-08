Mocking HTTP and HTTPS
======================

Registering responses
---------------------

HTTP entries match a method and a URI. The URI determines the host, port,
scheme, and path:

.. code-block:: python

    from mocket.mocks.mockhttp import Entry

    Entry.single_register(
        Entry.POST,
        "https://api.example.com/v1/items",
        status=201,
        body='{"created": true}',
        headers={
            "content-type": "application/json",
            "location": "/v1/items/123",
        },
    )

``Entry.single_register`` accepts ``body``, ``status``, ``headers``, and
``exception``. HTTP and HTTPS use the same registration API. The default port
is 80 for HTTP and 443 for HTTPS.

Use ``Entry.register`` to provide ``Response`` objects directly or to register
multiple responses:

.. code-block:: python

    from mocket.mocks.mockhttp import Entry, Response

    Entry.register(
        Entry.GET,
        "https://api.example.com/status",
        Response(body="starting", status=503),
        Response(body="ready", status=200),
    )

Responses are served in order. Once the final response is reached, it remains
the response for subsequent matching requests.

Request matching
----------------

By default, Mocket matches the HTTP method, host, port, path, and complete
query string. For example, an entry registered for
``https://api.example.com/search?q=mocket`` does not match
``/search?q=other``.

Set ``match_querystring=False`` to match a path regardless of its query:

.. code-block:: python

    Entry.single_register(
        Entry.GET,
        "https://api.example.com/search",
        body="any query",
        match_querystring=False,
    )

Custom matching
---------------

Pass ``can_handle_fun`` for matching rules beyond the default behavior. Mocket
calls the callback with the request path and a dictionary of query parameters
parsed by ``urllib.parse.parse_qs(..., keep_blank_values=True)``. Each value in
the dictionary is a list of strings.

.. code-block:: python

    import re

    Entry.single_register(
        Entry.GET,
        "https://api.example.com",
        body="user",
        can_handle_fun=lambda path, qs_dict: (
            bool(re.match(r"^/users/\d+$", path))
            and qs_dict.get("format") == ["json"]
        ),
    )

The callback fully defines matching for that entry; the URI's path and query
are not additionally checked. Do not combine ``can_handle_fun`` with
``match_querystring=False``: Mocket raises ``ValueError`` because the latter
setting would be ignored.

Request callbacks should be side-effect free because matching can be attempted
more than once while processing a request.

Exceptions and failures
-----------------------

Use ``exception`` to simulate a transport or protocol error:

.. code-block:: python

    import socket

    Entry.single_register(
        Entry.GET,
        "http://service.example.com/",
        exception=socket.error("connection reset"),
    )

Alternatively, include an exception among the responses passed to
``Entry.register``.

Inspecting requests
-------------------

HTTP requests are parsed and collected by Mocket. Inspect the most recent
request or the complete list during an active Mocket context:

.. code-block:: python

    from mocket import Mocket

    request = Mocket.last_request()
    assert request.method == "POST"
    assert request.path == "/v1/items"
    assert request.headers["content-type"] == "application/json"
    assert request.body == '{"name": "Ada"}'

``Mocket.request_list()`` returns all collected requests, and
``Mocket.has_requests()`` reports whether any were collected. Call
``Mocket.assert_fail_if_entries_not_served()`` to assert that every registered
entry was used at least once.

Strict mode
-----------

Strict mode blocks real socket operations that do not match a mock, preventing
tests from unexpectedly accessing the network. A blocked operation raises
``StrictMocketException``:

.. code-block:: python

    import pytest
    import requests

    from mocket import Mocketizer
    from mocket.exceptions import StrictMocketException


    with Mocketizer(strict_mode=True):
        with pytest.raises(StrictMocketException):
            requests.get("https://example.com/")

You can explicitly allow hosts or host-port pairs:

.. code-block:: python

    with Mocketizer(
        strict_mode=True,
        strict_mode_allowed=["localhost", ("metrics.example.com", 443)],
    ):
        ...

The same options are available on ``@mocketize``. ``strict_mode_allowed`` is
only valid when ``strict_mode=True``.

Troubleshooting
---------------

If a registered entry is not used, check the method, scheme, host, port, and
path. Query strings must match exactly by default, and parsed query values are
lists (for example, ``{"q": ["mocket"]}``). Use ``Mocket.last_request()`` to
inspect the request Mocket received. In strict mode, the exception includes
the attempted address, a preview of sent data, and registered entries.
