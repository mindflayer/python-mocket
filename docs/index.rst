Mocket documentation
====================

Mocket is a socket-mocking framework for Python. It helps test network clients
without requiring a live service, and also provides a low-level API for
building mocks for custom protocols.

Quick links
-----------

- `Getting started <getting-started.rst>`_ for installation and a first test.
- `HTTP mocking <http-mocking.rst>`_ for HTTP and HTTPS responses, request matching, and
  strict mode.
- `Client integrations <integrations.rst>`_ for asyncio, HTTPX, aiohttp, the illustrative Redis
  protocol example, HTTPretty, and pook.
- `Recording and custom sockets <recording-and-sockets.rst>`_ for recording
  traffic and custom socket mocks.

Mocket patches Python's ``socket`` and ``ssl`` behavior while active. It is
intended for tests and development, not as a replacement for a production
network service.
