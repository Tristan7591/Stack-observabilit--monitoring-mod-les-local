FROM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1

# The fixture uses only the standard library.
RUN python -m pip uninstall --yes setuptools wheel pip \
    && rm -rf /usr/local/lib/python3.14/ensurepip

WORKDIR /app
COPY --chown=65532:65532 --chmod=0444 fixture_runner.py /app/fixture_runner.py
USER 65532:65532

ENTRYPOINT ["python", "-I", "-B", "/app/fixture_runner.py"]
CMD ["self-test"]
