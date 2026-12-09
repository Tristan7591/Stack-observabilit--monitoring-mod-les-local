FROM python:3.15.0-alpine3.24@sha256:2699b90f4d562a22e2dd076c82f964032f64814204bff36d271a54ba4cc2c7e2

# The fixture uses only the standard library.
RUN python -m pip uninstall --yes setuptools wheel pip \
    && rm -rf /usr/local/lib/python3.14/ensurepip

WORKDIR /app
COPY --chown=65532:65532 --chmod=0444 fixture_runner.py /app/fixture_runner.py
USER 65532:65532

ENTRYPOINT ["python", "-I", "-B", "/app/fixture_runner.py"]
CMD ["self-test"]
