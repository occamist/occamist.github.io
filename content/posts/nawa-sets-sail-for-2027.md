---
title: "Nawa Sets Sail for 2027"
date: 2026-12-30T00:00:00+00:00
author: Talha Altinel
description: "A single binary to manage containers on a single host"
tags:
- go
- docker
- self-hosted
slug: nawa-sets-sail-for-2027
canonicalURL: https://occamist.dev/posts/nawa-sets-sail-for-2027
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
draft: false
cover:
  image: nawa-logo.png
  alt: nawa-logo
---

2027 is almost here! Before the year ends, I wanted to finalize one last thing:
[Nawa v0.0.1](https://github.com/occamist/nawa/releases/tag/v0.0.1), a self-hosted
container management tool for single-host machines, shipped as a single binary.

## Quick Start

To try it on your own machine, you need Docker and `openssl`. Replace `your-user` with your own username.

```shell
export JWT_SECRET=$(openssl rand -hex 32)
export ENCRYPTION_KEY=$(openssl rand -hex 32) # echo and save this

docker run -d --name nawa --restart unless-stopped --network host \
  -e JWT_SECRET -e ENCRYPTION_KEY \
  -e DATA_DIR=/home/your-user/nawa \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /home/your-user/nawa:/home/your-user/nawa \
  ghcr.io/occamist/nawa:latest
```

Then open `http://localhost:5555` and log in as `admin`. Get the initial password with
this command:

```shell
sudo cat /home/your-user/nawa/initial-admin-password
```

![Nawa login screen](/nawa-login.webp)

The dashboard shows live CPU, memory, disk and network usage of the host, along with your
active containers. You can also prune from here.

![Nawa dashboard](/nawa-dashboard.webp)

You can start, stop, remove and read the logs of your containers from one place.

![Nawa containers page](/nawa-containers.webp)

Nawa streams the logs live.

![Nawa live logs page](/nawa-logs.webp)

You can pull or remove images. There are pages for volumes and networks too.

![Nawa images page](/nawa-images.webp)

### Compose Stacks

Each stack lives in `DATA_DIR/stacks/{name}/compose.yaml`, and Nawa keeps the history of
that file. It also saves service hashes at deploy time to detect changes that you didn't
deploy yet.

![Nawa compose page](/nawa-compose.webp)

The revisions tab lists the earlier versions of a stack and shows what changed between them.

![Nawa compose revisions tab](/nawa-revisions.webp)

If you already have a compose file, put it in that path and refresh the compose page.
Set the environment values inside Nawa, and don't add `.env` files by hand. Nawa encrypts
the values with your `ENCRYPTION_KEY`.

## Production on a VPS

This is how I use it: a VPS with a domain pointing at it, and Traefik in front for HTTPS.

### Install Docker

On a fresh Ubuntu 26.04 server, install Docker Engine and the Compose plugin from
[Docker's apt repository](https://docs.docker.com/engine/install/ubuntu/):

```shell
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Run Nawa

1. Point an A record of your domain to your VPS, without a proxy such as Cloudflare in between.
2. Open ports 80 and 443.
3. Save the file below as `compose.yaml`.
4. Replace `replace-me`, `your-user`, `nawa.example.com` and `you@example.com`.
5. Start it with `sudo docker compose up -d`.
6. Open `https://nawa.example.com` and log in as `admin`.

```yaml
services:
  traefik:
    image: traefik:v3.8.3
    restart: unless-stopped
    command:
      - --global.checknewversion=false
      - --global.sendanonymoususage=false
      - --log.level=WARN
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.leresolver.acme.email=you@example.com
      - --certificatesresolvers.leresolver.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.leresolver.acme.tlschallenge=true
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - letsencrypt:/letsencrypt
    networks:
      - traefik-network

  nawa:
    image: ghcr.io/occamist/nawa:v0.0.1
    restart: unless-stopped
    environment:
      JWT_SECRET: replace-me # Run "openssl rand -hex 32"
      ENCRYPTION_KEY: replace-me # Run "openssl rand -hex 32" again
      DATA_DIR: /home/your-user/nawa # Replace your-user, here and in the volume
      HOST: 0.0.0.0
      COOKIE_SECURE: "true"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      # ⚠️ READ IT CAREFULLY. If you did it wrong, nawa will not start.
      # ⚠️ 1. FULL path only. No relative path (MUST)
      # ⚠️ 2. Left path === Right path (MUST)
      - /home/your-user/nawa:/home/your-user/nawa
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:5555/healthz"]
    networks:
      - traefik-network
    labels:
      traefik.enable: "true"
      traefik.http.routers.nawa.rule: Host(`nawa.example.com`)
      traefik.http.services.nawa.loadbalancer.server.port: "5555"
      traefik.http.routers.nawa.service: nawa
      traefik.http.routers.nawa.entrypoints: websecure
      traefik.http.routers.nawa.tls: "true"
      traefik.http.routers.nawa.tls.certresolver: leresolver
      # Each IP address can try to log in a burst of 5 times, then once every 3 minutes.
      traefik.http.routers.nawa-login.rule: Host(`nawa.example.com`) && Path(`/api/v1/auth/login`)
      traefik.http.routers.nawa-login.service: nawa
      traefik.http.routers.nawa-login.entrypoints: websecure
      traefik.http.routers.nawa-login.tls: "true"
      traefik.http.routers.nawa-login.middlewares: nawa-login-limit
      traefik.http.middlewares.nawa-login-limit.ratelimit.average: "5"
      traefik.http.middlewares.nawa-login-limit.ratelimit.period: 15m
      traefik.http.middlewares.nawa-login-limit.ratelimit.burst: "5"

networks:
  traefik-network:
    name: traefik-network

volumes:
  letsencrypt:
```

The initial password is in the same place as before:

```shell
sudo cat /home/your-user/nawa/initial-admin-password
```

Back up your `ENCRYPTION_KEY`. Protect access to Nawa like root access to the machine,
because the Docker socket gives Nawa full control of the Docker daemon.

## Bonus: How I Run a Docker App

Here is how I run my app, Lamia: I paste this into a new stack in Nawa and hit Deploy.

```yaml
services:
  lamia:
    image: ghcr.io/occamist/lamia:v0.0.12
    restart: always
    networks:
      - traefik-network
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.lamia.rule=Host(`invoice.supportingltd.co.uk`)"
      - "traefik.http.routers.lamia.entrypoints=websecure"
      - "traefik.http.services.lamia.loadbalancer.server.port=80"
      - "traefik.http.routers.lamia.service=lamia"
      - "traefik.http.routers.lamia.tls.certresolver=leresolver"

networks:
  traefik-network:
    external: true
```

Traefik handles the domain, certificate and HTTPS redirect, so no ports are published.

![Lamia deployed from the Nawa compose page](/nawa-lamia.webp)

## Final Words

This is a v0.0.1, so expect some rough edges. Give it a try from the
[Nawa GitHub Repository](https://github.com/occamist/nawa).

Found a bug? Spotted an issue? Have a brilliant idea to share? Don't hesitate to give me a
nudge!

Happy New Year, and may your containers stay afloat in 2027! 🎆🚢
