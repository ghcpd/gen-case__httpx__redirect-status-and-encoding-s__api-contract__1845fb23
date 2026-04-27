# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/models/test_responses.py::test_raise_for_status tests/test_decoders.py::test_invalid_content_encoding_header -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
