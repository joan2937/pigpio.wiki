I have implemented a callback function with pull-up settings on a raspberry pi 2 via python.
When I push the button connected to Ground and GPIO 18 I get a large amount of events triggered shortly one after another, see below.

Is there a simple way to implement debounce, e.g. ignore very fast state changes, but in the same time not losing intermediate state changes events? 

    Received pigpio input gpio=18 level=0 tick=979932104
    Received pigpio input gpio=18 level=1 tick=979932109
    Received pigpio input gpio=18 level=0 tick=979932114
    ...
    Received pigpio input gpio=18 level=0 tick=989808255
    Received pigpio input gpio=18 level=1 tick=989808260
    Received pigpio input gpio=18 level=0 tick=989808265

Use [set_glitch_filter](http://abyz.co.uk/rpi/pigpio/python.html#set_glitch_filter)

E.g. to ignore all transitions on GPIO 23 shorter than 100 µs.

```py
pi.set_glitch_filter(23, 100)
```