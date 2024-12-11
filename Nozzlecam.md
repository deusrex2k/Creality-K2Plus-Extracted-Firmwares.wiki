### Turn on the nozzlecam:

`echo 0 > /sys/class/gpio/gpio162/value`

### Capture the nozzle cam image

`/usr/bin/ai_capture 1`

### View the images:

`/mnt/UDISK/ai_image/flowdetect_img/`

### Turn off the nozzlecam:

`echo 1 > /sys/class/gpio/gpio162/value`