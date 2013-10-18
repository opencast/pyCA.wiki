# Notes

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

# Recording commands

Record from the camera module using raspivid, pipe the video into FFmpeg and directly mux it with audio from an ALSA source:

	raspivid -t 300000 -w 1280 -h 720 -b 2000000 -fps 30 -n -awb fluorescent -sa -10 -br 60 -co 50 -o - | \
	ffmpeg -y -ac 2 -f alsa -ar 16000 -i plughw:1  -r 30 -i pipe:0  -filter:a aresample=async=1 \
	-c:a flac -c:v copy -t 300 test.soundinterface.720p30.mkv