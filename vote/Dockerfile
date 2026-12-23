FROM python:3.13-slim-bookworm

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# Copied files stay owned by root: the app can read its code but not change it
COPY . .

# Run as a dedicated unprivileged user (the python image has none)
RUN groupadd --gid 10003 vote \
 && useradd --uid 10003 --gid vote --no-create-home --shell /usr/sbin/nologin vote
USER vote

# Listen on 8080 instead of 80, matching result
EXPOSE 8080

# --no-control-socket: gunicorn 27 otherwise tries to create an admin socket in
# $HOME, which this user does not have; the app does not use it.
CMD ["gunicorn", "app:app", "--bind", "0.0.0.0:8080", "--access-logfile", "-", "--no-control-socket"]
