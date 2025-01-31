We are looking into developing a Rockchip RK3588 conference capture solution.

# Requirements

## Minimum requirements
- 1 HDMI-Rx.
- 1 HDMI-Tx.
- Gigabit managed ethernet switch connected to 1 RGMII and MDIO.
- 2 channels balanced audio in, through 2 XLR connectors, with a 3.5mm socket connector nearby. Needs 48V phantom power.
- 2 channels balanced audio out, through 2 XLR connectors, with a 3.5mm socket connector nearby.
- Status display as a panel, attached to the case. Should have uptime, network info, audio volumes, and at least scaled down keyframes from the captured stream.
- 4GiB RAM is more than enough for FHD resolution.
- 16GiB eMMC should be enough for the fs.
- SD-Card slot for video/audio local storage.
- USB connected UART with like a CP210x/FT23x. Might make sense to make this micro-usb to keep people from trying to use it on modern hw like this.

## Nice to have
- Overlays on display engine, so that things "zombie-attack-mode" and other useful information can be displayed independently of the hdmi-rx stream.
- h.265 encoding, saves a lot of space and bandwidth if the hw is able to do it.
- 8GiB RAM over 2 channels of LPDDR4 to be able to support UHD resolution.
- 4 XLR inputs, so more than two microphones can be catered for.
- NVMe as an M2-2282. Fast bulk storage for raw h.264/h.265 video and audio.
- Either a touchscreen, or perhaps some buttons to handle a menu system. The latter would mean that the display panel could be better protected.
- Wifi, dual channel: so the network people can monitor the wifi functionality in the devrooms.
- Smallish internal battery to handle short power outages or rewiring.
- Exposing the other Gigabit Ethernet port will not go amiss, so the ethernet switch could be downstream, and this other port can be upstream.
- Sturdy aluminium case, so the whole device can withstand some abuse at conferences.

## Extra features for an unparalleled recording/live play/streaming all-in-one machine.

- Add DMX-512 support by exposing RS485 exposed as a DMX-512 5-pin XLR, through 2 external rs485 controllers.
- Exposing the second 8xI2S block with 12V, 5V and 3.3V over standard terminal headers. This would allow for an optional 16 channel on a daughterboard, making the whole device an all in one solution for conferences, small concerts and the like.

# Available development/test hardware

The cheapest board with HDMI-RX is the OKDO / Radxa Rock 5B with 4GiB RAM, is just under 155EUR at [rs-components](https://de.rs-online.com/web/p/rock-sbc-platinen/2563915) and at [conrad.de](https://www.conrad.de/de/p/radxa-rs119-d4p1-rock-5-b-4-gb-8-x-2-4-ghz-2998493.html)

One board that will help with both ethernet switch hardware development and balanced audio hardware development is [the Firefly ROC-RK3588-PC](https://en.t-firefly.com/product/industry/rocrk3588pc). It's a SOM on a base-board, which has a PCI-E 16x style edge connector which exposes (amongst many others) one RGMII interface and 2 mic channels and 2 headphone channels, and several voltages. It should be very doable to create a mezzanine style board with our desired hardware feature using an [amphenol 10146027-A40110LF](https://www.mouser.de/ProductDetail/Amphenol-FCI/10146027-A40110LF?qs=rrS6PyfT74c8ZXtVBgtVWQ%3D%3D). It can only be really be bought from the firefly store directly though.

# Available hw documentation

[The Technical Reference Manual is available](https://github.com/FanX-Tek/rk3588-TRM-and-Datasheet) as 2 massive and rather complete documents.

From a superficial glance, the HDMI-RX, display engine, h.264/h.265 encoding sections seem very complete, but the hardware seems an order of magnitude more complex than the hw on A20.

# Open source support

Below is a superficial view of the important (for us) bits and its current development status.

- HDMI-RX [is on its way to be merged](https://gitlab.collabora.com/hardware-enablement/rockchip-3588/linux/-/merge_requests/21). Audio is still missing it seems. As usual, mileage will vary.
- hw encoding should be possible through [Rockchip's "MPP"](https://github.com/rockchip-linux/mpp) and the respective downstream kernel side "support" in the [rockchip-linux kernel tree](https://github.com/rockchip-linux/kernel/tree/develop-5.10/drivers/video/rockchip/mpp). No blobs, not part of V4L or the kernel (properly), and definitely not upstream.
- display will be an untested mess when it comes to strange colour formats and overlays. We've been there with the A20 videobox project.

Comparatively (to the A20) it first seems relatively straight-forward and no REing is supposedly needed for our use-case, but there is a lot more standard hardware bringup with upstream necessary, and there will just be a lot of issues we will run into left and right. And we might want to put h.264/h.265 encoding into V4L proper.

# Comparison to A20 Videobox

## Advantages

* Ooomph.
* UHD versus FullHD (if at least two memory channels are used).
* USB3.0 and NVMe.
* Massive I2S capabilities, so we can choose a codec which suits our specs.
* h.265
* Software support should be okish, but remains to be seen.

## Disadvantages

* No pre-existing OSHW designs, so virtually no chance for OSHW.
* This also means that an external device maker has to produce a device for us, or sell it as part of its own portfolio.
* Much more expensive device overall.
* Will need active cooling.
* No direct audio, so some extra latency.
* A20 videobox had its driver support mostly solved for TFP401 capture.

# Memory usage and bandwidth

## HW support.

The RK5388 needs a minimum of 2 DRAM channels at lpDDR4 speeds, so twice 4266MiBps, or 8532MiBps. We should be able to probe the DRAM controller per channel monitors to gauge bandwidth usage.

Our HDMI RX block supports 3840x2160@60Hz when using HDMI-2.0, so this is our worst case scenario for bandwidth. This is RGB888 (aka, rgb 4:4:4) natively, and its DMA controller can handle both RGBA/ARGB8888 and RGB888. No FB compression is supported. This is a big bummer, as all other engines and memory size and bandwidth usage could have been vastly improved.

The display engine does RGBA/ARGB8888 and RGB888 natively, and can handle FB compression. We usually want an RGBx8888 native framebuffer, but we can have always have overlays with RGB888.

The VEPU580 encoding engine in the RK5388 can handle RGB888 natively and does YUV conversion internally, we do not need an extra block in there for handling nv12 conversion. VEPU580 might be much happier with FBC enabled.

It might make sense to go RGB888 all the way, as it saves us 25% space and memory bandwidth for no loss in fidelity, but it is usually a colour format that goes untested.

Since the HDMIRX does not do FBC, we might consider using the RGA3 (2d engine) to do fbc for us. But this gives us only limited direct bandwidth advantage, unless the advantage of scaling and media encoding is extreme. And this adds latency to the displayed picture. With the A20 we were able to get FullHD with with a max 2 frames delay (wait until the buffer is full, then flip and wait for the display engine to do its thing with the new buffer, which could also be a frame out), we should be able to match that if we have direct control of both engines. Latency kills RGA3 as a viable option to get FBC.

## Memory size calculation

One UHD frame (3840x2160) at either RGB888/RGBx8888 measures in at either 24.3 or 31.64MiB.

For display, 3 buffers will at least have to be used, so 3 frames need to remain in existence. If we use a second display, and/or a status display, another 3 buffers each might be in use, and these might not be the same as the ones used by the other displays.

The VEPU580 is very flexible, so only the original capture data needs to be kept around. We do need to budget for at least two groups of pictures being occupied by the video encoder. So absolute worst case is twice 30 frames.

The displays and media encoder might not be in sync, so 64 is a nice round number for buffers to be kept around. 64frames UHD frames at RGB888 comes in at 64*24.3MiB or 1518.75MiB. So we easily have room to spare.

## Memory bandwidth calculation.

Since the captured data is all stored in RAM, we only calculate the RAM bandwidth used, the same bandwidth will of course be used on the AXI bus.

For capture, at the HDMI-Rx side, at 60Hz, we use 1423.83MiBps. No FBC possible.

As for display, using a single HDMI out for the projector, we use the same bandwidth again, so 1423.83MiBps. Times two if we want to use the other HDMI-out.

If the status display is scaled down, then we will have to pull a multiple of lines from memory per line shown. Otherwise, we will use the same bandwidth as before, again, if we show the stream realtime. If we scale down, and the bandwidth goes up depending on how the hw scales, then we can always limit ourselves to a fraction of the framerate, or just to keyframes.

For media encoding, we use 30 frames per second, so 711.91MiBps. The created compressed video stream ram usage can be ignored. This engine could benefit from FBC.

On the Allwinner A20, i was able to abuse the video encoder thumbnail function (originally meant for JPEG) to generate a thumbnail for the status display. This sadly increased frame processing time noticeably, but it gave us a 1x, 2x, 4x scaled down picture ready for use on the status display. Whether this is also possible on rk3588 for H264/H265/VP9 encoding, and what the effect on processing time and memory bandwidth, remains to be seen.

lpDDR4 has a theoretical bandwidth of 4266MiBps per channel. With a single display, we have 2.5 * 60 * 24.3MiB = 3645.0MiBps, which is pretty close to the bandwidth of single channel DRAM controller already. If we then want a full resolution, full rate status/ui display, we have 3.5 * 60 * 24.3MiB = 5103.0MiBps. Add scaling, and it will be much worse. Another HDMI projector showing the same picture would bump this to 6561.0MiBps, getting awfully close to max available bandwidth again.

RK3588 seems to require a minimum of 2 channels for its DRAM controller. This matches our needs.

# Audio

## Balanced audio

We can relatively easily achieve balanced audio by attaching the requisite balanced line drivers and receivers, and peripheral support to standard audio codecs. There is a [THAT Corp design note](https://github.com/rk3588-videobox/documentation/blob/master/audio/thatcorp/dn140.pdf) describing possible setups, even including phantom power.

Or we could include high quality DAC/ADCs which are already differential, like the AK5538VN/AK5558VN.

## 48V phantom power

The Sennheiser AVX microphones (as now owned in bulk by FOSDEM) needs 48V phantom power so they power on/off automatically when "the camera" is turned on/off.

Do we want to be able to control the whole phantom power supply through a gpio, or do we want to control individual channels?

## Available channels

Both the RK5388 has no built in analog audio in or out and depends on external codecs. The Radxa and Firefly boards use the [ES8316](http://everest-semi.com/pdf/ES8316%20PB.pdf), and [ES8388](https://dl.radxa.com/rock2/docs/hw/ds/ES8388%20user%20Guide.pdf) audio codecs respectively. Both have 2 ADC and 2 DACs and thus 2 channels in each direction, and thus use 1 input and 1 output i2s connection.

The RK3588 has I2S0 which seems to not be multiplexed with anything important. This can provide 2 I2S out connections, and 2 I2S in, and a further pair of pins which are multiplex-able between in or out.

We could therefore combine an 8 channel ADC like the AK5538VN with a 4 channel DAC like the AK4452VN, but this leaves the amplification to us. Or we can try to use the a 6 channel-in and 8 channel out codec, and ignore two out channels. Or we can use a a 4-4 codec like the AK4619.

## DMX-512

Adding a dual-channel DMX-512 port (5-pin XLR) might further increase the customer base of this device.

The opendmx device is basically a FTDI usb-to-parallel converter attached to a maxim (now Analog devices) RS485 transceiver. Investigate whether we can use one of the many built in UARTs, or other IO for this. Worst case scenario, we attach this to a usb bus.