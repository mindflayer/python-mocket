Recording and custom socket mocks
=================================

Recording and replaying traffic
-------------------------------

Set ``truesocket_recording_dir`` to record traffic made through true sockets.
The first run makes a real network request and stores its response. Later runs
of the same test replay the stored response, provided they use the same
recording directory and namespace:

.. code-block:: python

    import requests

    from mocket import mocketize


    @mocketize(truesocket_recording_dir="./recordings")
    def test_recorded_http():
        response = requests.get("https://httpbin.org/ip")
        assert response.status_code == 200

Recordings are stored as JSON files in the configured directory. Decorated
tests get a stable namespace derived from the test name; when using
``Mocketizer`` directly, specify one to choose the recording filename:

.. code-block:: python

    from mocket import Mocket, Mocketizer

    with Mocketizer(
        namespace="my-test",
        truesocket_recording_dir="./recordings",
    ):
        # Make a request while Mocketizer is active.
        print(Mocket.get_namespace())

Inspect the active recording directory and namespace with
``Mocket.get_truesocket_recording_dir()`` and ``Mocket.get_namespace()``.
Recording uses ``xxhash`` when available and falls back to ``hashlib.md5``.
Install ``mocket[speedups]`` to enable the optional faster hash implementation.

Low-level socket mocks
----------------------

For protocols other than HTTP, register a ``MocketEntry`` for the target
``(host, port)``. The small Redis example is also built on Mocket's socket
mocking framework; it demonstrates protocol extensibility rather than
providing a general-purpose Redis mock:

.. code-block:: python

    import socket

    from mocket import Mocket, MocketEntry, Mocketizer


    with Mocketizer():
        Mocket.register(
            MocketEntry(("example.com", 9000), [b"hello from the mock\r\n"])
        )

        with socket.create_connection(("example.com", 9000)) as connection:
            connection.sendall(b"ping\r\n")
            assert connection.recv(4096) == b"hello from the mock\r\n"

``MocketEntry`` accepts a single response or a sequence of responses. For
custom matching and request handling, subclass it and override ``can_handle``,
``collect``, or ``get_response``. Responses are consumed in order; an exception
in the response sequence is raised when that response is requested.

For a complete custom mock example, see the
`mocketoy project <https://github.com/mindflayer/mocketoy>`_.
