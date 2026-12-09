FROM python:3.15.0-alpine3.24@sha256:2699b90f4d562a22e2dd076c82f964032f64814204bff36d271a54ba4cc2c7e2

RUN python -m pip uninstall --yes pip \
    && rm -rf /usr/local/lib/python3.14/ensurepip \
    && mkdir -p /reports \
    && chown 65532:65532 /reports
WORKDIR /app
COPY --chown=65532:65532 --chmod=0444 main.py engine.py /app/
USER 65532:65532
HEALTHCHECK --interval=20s --timeout=3s --start-period=60s CMD ["python", "-E", "-s", "-B", "/app/main.py", "--health"]
ENTRYPOINT ["python", "-E", "-s", "-B", "/app/main.py"]
