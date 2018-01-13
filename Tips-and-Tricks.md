# Drops
If you encounter a few frame drops, especially before or while uploading/saving a frame, you can set the bufferlength option in the input section. By default it is 1000 milliseconds. Try increase to 1500 or 2000 for example:
```
input:
  type: alsa
  samplerate: 48000
  basefreq: 10138500
  bufferlength: 2000
```