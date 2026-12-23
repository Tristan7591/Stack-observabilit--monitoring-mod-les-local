FROM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1

RUN python -m pip uninstall --yes pip \
    && rm -rf /usr/local/lib/python3.14/ensurepip \
    && mkdir -p /reports \
    && chown 65532:65532 /reports
WORKDIR /app
COPY --chown=65532:65532 --chmod=0444 main.py engine.py /app/
USER 65532:65532
HEALTHCHECK --interval=20s --timeout=3s --start-period=60s CMD ["python", "-E", "-s", "-B", "/app/main.py", "--health"]
ENTRYPOINT ["python", "-E", "-s", "-B", "/app/main.py"]
