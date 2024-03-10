We are looking into developing a Rockchip RK3588 conference capture solution.

# Hardware requirements

## Minimum requirements
- 1 HDMI-Rx.
- 1 HDMI-Tx.
- Gigabit managed ethernet switch connected to 1 RGMII and MDIO.
- 2 channels balanced audio in, through 2 XLR connectors, with a 3.5mm socket connector nearby. Needs phantom power.
- 2 channels balanced audio out, through 2 XLR connectors, with a 3.5mm socket connector nearby.
- 4GiB RAM is enough (see memory use calculation).
- 16GiB eMMC should be enough for the fs.
- SD-Card slot for video/audio local storage.
- USB connected UART with like a CP210x/FT23x. Might make sense to make this micro-usb to keep people from trying to use it on modern hw like this.

## Nice to have
- NVMe as an M2-2282. Fast bulk storage for raw h.264 video and audio.
- Panel for status display and monitoring, perhaps touch, perhaps some buttons to handle a menu system, in which case a touchscreen is superfluous and the panel can be better protected.
- Smallish internal battery.
- Exposing the other Gigabit Ethernet port will not go amiss.
- Wifi, dual channel: so the network people can monitor the wifi functionality in the devrooms. 

## Memory use calculation

One UHD frame (3840x2160) at either RGB888/RGB8888 measures in at either 24.3 or 31.64MiB. For display, 3 buffers will at least have to be used, but the display engine does RGB888 natively. Since the VEPU580 encoding engine in the RK5388 can handle RGB888 natively (Woohoo, 25% bandwidth and space saved!) and does YUV conversion internally, we do not need an extra block in there for handling nv12 conversion... But... We do need to budget for at least two groups of pictures being occupied by the video encoder. So twice 30 frames. So make that 64frames at 24.3MiB is just over 1.519GiB.

Using RGB888 saves us 486MiB per second in a lot of for all blocks involved, We also save about 486MiB worth of RAM.

# Available hw documentation

[The Technical Reference Manual is available](https://github.com/FanX-Tek/rk3588-TRM-and-Datasheet) as 2 massive and rather complete documents. Git clone this as you read this wiki page, if you have not done so already.

From a superficial glance, the HDMI-RX, display engine, h.264 encoding sections seem very complete, but an order of magnitude more complex than the hw on A20.

# Available hardware

The cheapest board with HDMI-RX is the OKDO / Radxa Rock 5B with 4GiB RAM, is just under 155EUR at [rs-components](https://de.rs-online.com/web/p/rock-sbc-platinen/2563915) and at [conrad.de](https://www.conrad.de/de/p/radxa-rs119-d4p1-rock-5-b-4-gb-8-x-2-4-ghz-2998493.html)

One board that will help with both ethernet switch hardware development and balanced audio hardware development is [the Firefly ROC-RK3588-PC](https://en.t-firefly.com/product/industry/rocrk3588pc). It's a SOM on a base-board, which has a PCI-E 16x style edge connector which exposes (amongst many others) one RGMII interface and 2 mic channels and 2 headphone channels, and several voltages. It should be very doable to create a mezzanine style board with our desired hardware feature using an [amphenol 10146027-A40110LF](https://www.mouser.de/ProductDetail/Amphenol-FCI/10146027-A40110LF?qs=rrS6PyfT74c8ZXtVBgtVWQ%3D%3D). It can only be really be bought from the firefly store directly though.

# Driver support

Below is a superficial view of the important (for us) bits and its current development status.

- HDMI-RX [is on its way to be merged](https://gitlab.collabora.com/hardware-enablement/rockchip-3588/linux/-/merge_requests/21). Audio is still missing it seems. As usual, mileage will vary.
- hw encoding should be possible through [Rockchip's "MPP"](https://github.com/rockchip-linux/mpp) and the respective downstream kernel side "support" in the [rockchip-linux kernel tree](https://github.com/rockchip-linux/kernel/tree/develop-5.10/drivers/video/rockchip/mpp). No blobs, not part of V4L or the kernel (properly), and definitely not upstream.
- display will be an untested mess when it comes to strange colour formats and overlays.

Nothing impossible here, no REing needed, there will just be a lot of issues we will run into.