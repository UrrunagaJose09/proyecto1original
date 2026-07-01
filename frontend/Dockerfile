FROM python:3.11

WORKDIR /app

COPY . .

RUN pip install --no-cache-dir -r requirements.txt

CMD ["reflex", "run", "--env", "prod", "--backend-host", "0.0.0.0"]

