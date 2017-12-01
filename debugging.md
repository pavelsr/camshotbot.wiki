Problems appeared mostly due to ffmpeg errors.

Typical errors:

```
[h264 @ 0x74d086f0] error while decoding MB 63 44, bytestream -8
[image2 @ 0x74b0b760] Could not get frame filename number 2 from pattern 'latest.jpg' (either set updatefirst or use a pattern like %03d within the filename pattern)
av_interleaved_write_frame(): Invalid argument
```

So firstly make sure that screenshots are saving fine bu running this from 


```
docker run -it --network host -v $(pwd):/tmp/workdir pavelsr/ffmpeg-raspberry:alpine -hide_banner -loglevel debug -i rtsp://192.168.31.179//ch0.h264 -f image2 -vframes 1 latest.jpg
```

Options:

```
-f fmt              force format
-vf filter_graph    set video filters
-vframes 1 
-y                  overwrite output files
```

then try to run docker without docker-compose:

```
docker run -it --network host -v $(pwd):/tmp/workdir pavelsr/ffmpeg-raspberry:alpine -hide_banner -loglevel debug -i rtsp://192.168.31.179//ch0.h264 -f image2 -vf fps=1/3 -update 1 -y latest.jpg

```

