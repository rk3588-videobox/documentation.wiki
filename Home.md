We are looking into developing a Rockchip RK3588 conference capture solution.

# Requirements

## Minimum requirements
- 1 HDMI-Rx.
- 1 HDMI-Tx.
- Gigabit managed ethernet switch connected to 1 RGMII and MDIO.
- 2 channels balanced audio in, through 2 XLR connectors, with a 3.5mm socket connector nearby. Needs 48V phantom power.
- 2 channels balanced audio out, through 2 XLR connectors, with a 3.5mm socket connector nearby.
- Status display as a panel, attached to the case. Should have uptime, network info, audio volumes, and at least scaled down keyframes from the captured stream.
- 4GiB RAM is enough (see memory use calculation).
- 16GiB eMMC should be enough for the fs.
- SD-Card slot for video/audio local storage.
- USB connected UART with like a CP210x/FT23x. Might make sense to make this micro-usb to keep people from trying to use it on modern hw like this.

## Nice to have
- Overlays on display engine, so that things "zombie-attack-mode" and other useful information can be displayed independently of the hdmi-rx stream.
- h.265 encoding, saves a lot of space and bandwidth if the hw is able to do it.
- 4 XLR inputs, so more than two speakers can be catered for.
- NVMe as an M2-2282. Fast bulk storage for raw h.264/h.265 video and audio.
- Either a touchscreen, or perhaps some buttons to handle a menu system. The latter would mean that the display panel could be better protected.
- Wifi, dual channel: so the network people can monitor the wifi functionality in the devrooms.
- Smallish internal battery to handle short power outages or rewiring.
- Exposing the other Gigabit Ethernet port will not go amiss, so the ethernet switch could be downstream, and this other port can be upstream.
- Sturdy aluminium case, so the whole device can withstand some abuse at conferences.

## Extra features for an unparalleled recording/live play/streaming all-in-one machine.

- Add DMX-512 support by exposing RS485 exposed as a DMX-512 5-pin XLR, through 2 external rs485 controllers.
- Exposing the second 8xI2S block with 12V, 5V and 3.3V over standard terminal headers. This would allow for an optional 16 channel on a daughterboard, making the whole device an all in one solution for .

# Memory usage and bandwidth

## Memory use calculation

One UHD frame (3840x2160) at either RGB888/RGB8888 measures in at either 24.3 or 31.64MiB.

For display, 3 buffers will at least have to be used, but the display engine does RGB888 natively.

Since the VEPU580 encoding engine in the RK5388 can handle RGB888 natively and does YUV conversion internally, we do not need an extra block in there for handling nv12 conversion. We do need to budget for at least two groups of pictures being occupied by the video encoder. So twice 30 frames.

So all in, we should be able to handle 64frames at 24.3MiB which is is 1518.75MiB. or 2024.96MiB at 31.64MiB per frame. 4GiB of memory is sufficient.

### Using RGB888 over (A)RGB8888

For 64 frames at UHD resolution (4x the pixels of FullHD), we will use 1518.75MiB for RGB888 and 2024.96MiB for (A)RGB8888: a saving of 506.21MiB.

Since the captured data is stored in RAM, we only calculate the RAM bandwidth used, the same bandwidth will be used on the AXI bus.

For capture, at the HDMI-Rx side, at 60Hz, we use 1423.83MiBps versus 1898.44MiBps, saving 474.61MiBps.
This is replicated for the HDMI out used for the projector.
If the status display is scaled down, then we will have to pull a multiple of lines from memory per line shown. Otherwise, we will use the same bandwidth as before, again, if we show the stream realtime. If we scale down, and the bandwidth goes up depending on how the hw scales, then we can always limit ourselves to keyframes.
For H.264 encoding, we use 30 frames per second, so 711.91MiBps versus 949.22MiBps, saving 237.30MiBps.

So when we implement RGB888, we use at least 3 x 1423.83MiBps plus 711.91MiBps, for a total of 4983.40MiBps. For ARGB8888 we use 3 * 1898.44MiBps plus 949.22MiBps, for a total of 6644.54MiBps. So we save 1661.14MiBps of memory/AXI bus bandwidth by being able to use RGB888 at UHD resolutions.

## LPDDR4 bandwidth: 4266MiBps per channel? -- that can't be right.

When we use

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

Comparatively (to the A20) it first seems relatively straight-forward and no REing is supposedly needed for our use-case, there will just be a lot of issues we will run into left and right. And we might want to put h.264/h.265 encoding into V4L proper.

# Comparison to A20 Videobox

## Advantages

* Ooomph.
* UHD versus FullHD.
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

# Audio

## Balanced audio

We can relatively easily achieve balanced audio by attaching the requisite balanced line drivers and receivers, and peripheral support to standard audio codecs. There is a [THAT Corp design note](https://github.com/rk3588-videobox/documentation/blob/master/audio/thatcorp/dn140.pdf) describing possible setups, even including phantom power.

## 48V phantom power

The Sennheiser AVX microphones (as now owned in bulk by FOSDEM) needs 48V phantom power so they power on/off automatically when "the camera" is turned on/off.

Do we want to be able to control the whole phantom power supply through a gpio, or do we want to control individual channels?



 the headphone output and mic output on the PCI-Express 16x connector of the FireFly board. There is a [THAT Corp design note](https://github.com/rk3588-videobox/documentation/blob/master/audio/thatcorp/dn140.pdf) describing possible setups, even with phantom power. 

## Available channels

Both the RK5388 has no built in analog audio in or out and depends on external codecs. The Radxa and Firefly boards use the [ES8316](http://everest-semi.com/pdf/ES8316%20PB.pdf), and [ES8388](https://dl.radxa.com/rock2/docs/hw/ds/ES8388%20user%20Guide.pdf) audio codecs. Both have 2 ADC and 2 DACs and thus provide 2 channel input and 2 channel output.

We could also just replace these chips with a 4 ADC and 4 DAC devices, like the [Asahi Kasei AK4619](https://www.mouser.de/datasheet/2/1431/ak4619vn_en_datasheet-3010069.pdf) codec, and get 4 microphones attached. The RK3588 has 4 I2S blocks, 2 with 8 in and out, and 2 with 2 in and out, we are an actual order of magnitude overprovisioned there.

## DMX-512

Adding a dual-channel DMX-512 port (5-pin XLR) might further increase the customer base of this device.

The opendmx device is basically a FTDI usb-to-parallel converter attached to a maxim (now Analog devices) RS485 transceiver. Investigate whether we can use one of the many built in UARTs, or other IO for this. Worst case scenario, we attach this to a usb bus.

## Testing hardware

The FireFly board exposes an abused PCI-Express 16x connector that exposes headphone and mic outputs.