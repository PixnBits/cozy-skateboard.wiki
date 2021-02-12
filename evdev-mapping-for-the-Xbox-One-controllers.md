# evdev mapping for the Xbox One controllers

```
{
  code: 'BTN_THUMBR',
  value: 1, //
  time: { tv_sec: 1613021361, tv_usec: 851439 }
}
```

## EV_KEY
`value` is 1 down/pressed, 0 up/not pressed

* `BTN_THUMBR` right joystick click
* `BTN_THUMBL` left joystick click
* `BTN_SELECT` tiled windows?
* `BTN_START` hamburger
* `BTN_X` X/Blue
* `BTN_Y` Y/Yellow
* `BTN_A` A/Green
* `BTN_B` B/Red
* `BTN_TL` left bumper
* `BTN_TR` right bumper

## EV_ABS
`value` granularity depends on the code/button:

* D-pad
  * `ABS_HAT0X`
    * -1 left
    *  0 center
    *  1 right
  * `ABS_HAT0Y`
    * -1 up
    *  0 center
    *  1 down
* top/left joystick
  * `ABS_X`: -32k to +32k (signed 2^16, 2 bytes)
  * `ABS_Y`
* right joystick
  * `ABS_RX`
  * `ABS_RY`
* left trigger `ABS_Z`
  * 0 released to 1024 (2^10) pressed
* right trigger `ABS_RZ`
  * 0 released to 1024 pressed
