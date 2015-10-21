I have implemented a callback function with pull-up settings on a raspberry pi 2 via python.
When I push the button connected to Ground and GPIO 18 I get a large amount of events triggered shortly one after another, see below.

Is there a simple way to implement debounce, e.g. ignore very fast state changes, but in the same time not losing intermediate state changes events? 

Received pigpio input gpio=18 level=0 tick=979932104
Received pigpio input gpio=18 level=1 tick=979932109
Received pigpio input gpio=18 level=0 tick=979932114
Received pigpio input gpio=18 level=1 tick=979932119
Received pigpio input gpio=18 level=0 tick=979932139
Received pigpio input gpio=18 level=1 tick=979932154
Received pigpio input gpio=18 level=0 tick=979932169
Received pigpio input gpio=18 level=1 tick=980086310
Received pigpio input gpio=18 level=0 tick=980086315
Received pigpio input gpio=18 level=1 tick=980086320
Received pigpio input gpio=18 level=0 tick=989807700
Received pigpio input gpio=18 level=1 tick=989807735
Received pigpio input gpio=18 level=0 tick=989807750
Received pigpio input gpio=18 level=1 tick=989807980
Received pigpio input gpio=18 level=0 tick=989807985
Received pigpio input gpio=18 level=1 tick=989808000
Received pigpio input gpio=18 level=0 tick=989808005
Received pigpio input gpio=18 level=1 tick=989808035
Received pigpio input gpio=18 level=0 tick=989808070
Received pigpio input gpio=18 level=1 tick=989808075
Received pigpio input gpio=18 level=0 tick=989808105
Received pigpio input gpio=18 level=1 tick=989808110
Received pigpio input gpio=18 level=0 tick=989808120
Received pigpio input gpio=18 level=1 tick=989808125
Received pigpio input gpio=18 level=0 tick=989808130
Received pigpio input gpio=18 level=1 tick=989808160
Received pigpio input gpio=18 level=0 tick=989808175
Received pigpio input gpio=18 level=1 tick=989808180
Received pigpio input gpio=18 level=0 tick=989808190
Received pigpio input gpio=18 level=1 tick=989808195
Received pigpio input gpio=18 level=0 tick=989808200
Received pigpio input gpio=18 level=1 tick=989808210
Received pigpio input gpio=18 level=0 tick=989808220
Received pigpio input gpio=18 level=1 tick=989808225
Received pigpio input gpio=18 level=0 tick=989808230
Received pigpio input gpio=18 level=1 tick=989808235
Received pigpio input gpio=18 level=0 tick=989808255
Received pigpio input gpio=18 level=1 tick=989808260
Received pigpio input gpio=18 level=0 tick=989808265
