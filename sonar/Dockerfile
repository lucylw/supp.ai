FROM python:3.15.2-alpine

WORKDIR /usr/src/local/skiff/sonar

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY ping.py .

ENV PYTHONUNBUFFERED=1

ENTRYPOINT [ "python" ]
CMD [ "ping.py" ]
