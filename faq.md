# Questions fréquentes

* Does it work on Raspberry Pi 3?
> It suppports Mac as well as all versions of the Raspberry Pi (1, 2 and 3)
* What mic or speakers should I use?
> USB mic or webcam with built-in mic (I use the Blue Yeti)  
> USB or jack-plugged speakers
* Google Chromium Speech API now closed?
> Jarvis still works with existing Chromium Speech API keys if you have already one  
> Google Cloud Speech API is in preview phase, once live will be used by Jarvis
* Is it possible to perform an http GET request with Jarvis?
> Yes `*DO*THAT*==wget -qO /dev/null "http://you_http_request" & say "Done"`
* What is the meaning of - ? and # characters that are displayed when I speak?
> `-` the recorded sound was too short (when waiting to hear "JARVIS")  
> `#` the recorded sound was too long (when waiting to hear "JARVIS")  
> `?` the recoded sound couldn't be transcribed to valid text
* `rec FAIL formats: can't open input hw:1,0: snd_pcm_hw_params error: Input/output error`
> Your USB mic has gone in error, quit jarvis & re-plug it or reset the USB port:  
```
pkill jarvis.sh # exit jarvis
lsusb # identify Bus XXX Device YYY of your mic
sudo ./usbreset /dev/bus/usb/XXX/YYY # with XXX and YYY from above
```
* `FATAL_ERROR: "continuous.c", line 153: Failed to calibrate voice activity detection`
> You might be using the wrong `pocketsphinx` version installed with `apt-get`. You must compile the latest version:  
> `sudo apt-get remove pocketshpinx; jarvis.sh -i` and accept to install `pocketsphinx`