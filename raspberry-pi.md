# docker-compose file for raspberry pi

```
version: '2'

services:

  bot:
    restart: always
    # build: .
    image: pavelsr/camshotbot
    container_name: myfablab_camera_bot
    environment:
      CAMSHOTBOT_FFMPEG_DOCKER: 1 # or name of running ffmpeg container
      CAMSHOTBOT_LAST_SHOT_FILENAME: latest.jpg
      CAMSHOTBOT_POLLING: 1 # set if server has no public domain
      CAMSHOTBOT_STREAM_URL: "rtsp://192.168.31.179//ch0.h264"    # needed for status only, may not work
      CAMSHOTBOT_TELEGRAM_API_TOKEN: 452275491:AAFxU36J8zFXik7stgfrPATxIHbR2RtVIVY
    volumes:
      - ${PWD}:/root/www/
    working_dir: /root/www
    command: ["camshotbot", "daemon", "-l", "http://*:8080"]

  ffmpeg:
    restart: always
    image: pavelsr/ffmpeg-raspberry:alpine
    container_name: fablab_ffmpeg
    command: ["ffmpeg", "-hide_banner", "-loglevel", "error", "-i", "rtsp://192.168.31.179//ch0.h264", "-f", "image2", "-vf", "fps=1/3", "-y", "-update", "1", "latest.jpg" ]
    volumes:
      - ${PWD}:/tmp/workdir
    network_mode: "host"
```

## Installing docker-compose on raspberry pi:

```
pip install docker-compose

```