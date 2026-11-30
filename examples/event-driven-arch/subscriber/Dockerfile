# SPDX-License-Identifier: Apache-2.0
# Python 3.13.18; install only verified wheels from the resolved dependency lock.
FROM python@sha256:f25cbd3f7c73c28bdcab476c93c93a2ec90970a8f5b8a7810533654207822390
ENV PYTHONDONTWRITEBYTECODE=1
RUN groupadd -r subscriber && useradd -r -g subscriber -u 1000 subscriber
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir --only-binary :all: --require-hashes -r requirements.txt
COPY subscriber.py ./
USER subscriber
CMD ["python", "subscriber.py"]
