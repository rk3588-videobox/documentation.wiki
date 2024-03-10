We are looking into developing a Rockchip RK3588 conference capture solution.

# Hardware requirements

## minimum requirements
- 1 HDMI-Rx.
- 1 HDMI-Tx.
- Gigabit managed switch connected to 1 RGMII.
- 2 channels balanced audio in, through 2 XLR connectors, with a 3.5mm socket connector nearby. Needs phantom power.
- 2 channels balanced audio out, through 2 XLR connectors, with a 3.5mm socket connector nearby.
- 4GiB RAM is enough (see memory use calculation).
- 16GiB eMMC should be enough for the fs.
- SD-Card slot.
- USB connected UART with like a CP210x/FT23x. Might make sense to make this micro-usb to keep people from trying to use it on modern hw like this.

## Nice to have
- nvme storage.
- Panel for status display, perhaps touch, perhaps some buttons to handle a menu system, in which case a touchscreen is superfluous and the panel can be better protected.
- Internal battery

## Memory use calculation

One UHD frame (3840x2160) at either RGB888/RGB8888 measures in at either 24.3 or 31.64MiB. For display, 3 buffers will at least have to be used, but the display engine does RGB888 natively. Since the VEPU580 encoding engine in the RK5388 can handle RGB888 natively (Woohoo, 25% bandwidth and space saved!) and does YUV conversion internally, we do not need an extra block in there for handling nv12 conversion... But... We do need to budget for at least two groups of pictures being occupied by the video encoder. So twice 30 frames. So make that 64frames at 24.3MiB is just over 1.519GiB.

Using RGB888 saves us 486MiB per second in a lot of for all blocks involved, We also save about 486MiB worth of RAM.