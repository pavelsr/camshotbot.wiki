Just some simple examples how to run bot via Docker in different situations

## compose file for polling (minimal setup)

```docker

version: '2'

services:

  bot:
    restart: always
    image: pavelsr/camshotbot
    container_name: fablab_camshotbot
    environment:
     CAMSHOTBOT_TELEGRAM_API_TOKEN: ''
     CAMSHOTBOT_POLLING: 1 # set if server has no public domain
     CAMSHOTBOT_FFMPEG_DOCKER: fablab_ffmpeg # any value or name of running ffmpeg container
     CAMSHOTBOT_STREAM_URL: "rtsp://10.132.193.9//ch0.h264"    # needed for status only, if you use VPN ping may not work
    volumes:
      - ${PWD}:/root/www/
    working_dir: /root/www
    command: ["camshotbot", "daemon"]
    network_mode: "bridge"

  ffmpeg:
    restart: always
    image: jrottenberg/ffmpeg:3.3-alpine
    container_name: fablab_ffmpeg
    command: ["-hide_banner", "-loglevel", "error", "-i", "rtsp://10.132.193.9//ch0.h264", "-f", "image2", "-vf", "fps=1/3", "-y", "-update", "1", "latest.jpg" ]
    volumes:
      - ${PWD}:/tmp/workdir
    network_mode: "host"

```

Assuming that RTSP stream from security camera is available by `rtsp://10.132.193.9//ch0.h264` address under `host` network

## compose file for webhook 

(assume that you use [nginx-proxy](https://github.com/jwilder/nginx-proxy))

If you see in `/status` `Connection timed out` error check `curl -X POST https://<bot_domain>/<api_token>` or send some fake data.

Also check all requirements from https://core.telegram.org/bots/webhooks

You can update certificates manually:

```
rm -rf ../certs/camerabot.fablab61.ru
docker exec -it letsencrypt-nginx-proxy-companion ./update_certs
```


## Dockerfile for pavelsr/camerabot

```docker
FROM alpine
LABEL maintainer "Pavel Serikov <pavelsr@cpan.org>"

ENV EV_EXTRA_DEFS -DEV_NO_ATFORK

RUN apk update && \
  apk add ffmpeg perl perl-io-socket-ssl perl-dbd-pg perl-dev g++ make wget curl && \
  curl -L https://cpanmin.us | perl - App::cpanminus && \
  cpanm Telegram::CamshotBot -M https://cpan.metacpan.org && \
  apk del perl-dev g++ make wget curl && \
  rm -rf /root/.cpanm/* /usr/local/share/man/*
```


## debug ffmpeg

If something is wrong with getting screenshots via ffmpeg at your host try to install ffmpeg package natively, run same command as docker container and check output after Ctrl+C

 ## command options

In theory such command will be a little faster:

```
command: ["-hide_banner", "-loglevel", "debug", "-i", "rtsp://10.132.193.9//ch1.h264", "-c:v", "libx264", "-analyzeduration", "10000000", "-probesize", "1000000", "-t", "1", "-rtsp_transport", "tcp", "-f", "image2", "-vf", "fps=1/3", "-y", "-update", "1", "latest.jpg" ]
```