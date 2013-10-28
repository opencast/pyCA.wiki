## Notes

This section contains some notes about thing we found out after running some practical tests.

* It is really important to make sure that the same frame rate was set in both raspivid and ffmpeg.
* Our cheap [USB sound card](http://reichelt.de/?ARTICLE=132569) seems to work better than our expensive
  USB sound interface. The effect with the sound interface is that approx. every minute we get a second
  of audio rubbish.
   * Guess: The native format you get from the Audio interface is S32_LE. From the USB sound card it is
     only S16_LE. This means that we have to handle less data if we use the USB sound card.
   * Reducing the video bit rate/size does not help.
* A separate recording of video and audio improves the stability and quality (less audio buffer problems, …) 
  but audio and video will probably be a bit asynchronous.
* Do not plug the USB sound card directly into the Raspberry Pi as you will pick up a lot of noise. A
  dedicated power supply (USB hub) will help a lot.
* Try out different frame rates if you want to record a projection.
* It seems that `raspivid -o xy.h264` stops working after it had written ~2GB. For my next try I will use `raspivid -o - > xy.h264`

## Recording commands

Record from the camera module using raspivid, pipe the video into FFmpeg and directly mux it with audio
from an ALSA source:

    raspivid -t 300000 -w 1280 -h 720 -b 2000000 -fps 30 -n -awb fluorescent -sa -10 -br 60 -co 50 -o - | \
       ffmpeg -y -ac 2 -f alsa -ar 16000 -i plughw:1  -r 30 -i pipe:0  -filter:a aresample=async=1 \
       -c:a flac -c:v copy -t 300 test.soundinterface.720p30.mkv

Record from the camera module using raspivid and in parallel, record from an ALSA source using arecord. Mux
both files together afterwards using FLAC for audio encoding:

    raspivid -t 300000 -w 1280 -h 720 -b 2000000 -fps 30 -n -awb fluorescent -sa -10 -br 60 -co 50 -o v.h264 | \
       arecord -D plug:default -f S16_LE -c 1 -r 16000 -d 300 a.wav; \
       ffmpeg -y -i a.wav  -r 30 -i v.h264  -filter:a aresample=async=1 -c:a flac -c:v copy av.mkv