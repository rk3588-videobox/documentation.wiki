We are looking into developing a Rockchip RK3588 conference capture solution.

Hardware minimum requirements:
- 1 HDMI-Rx.
- 1 HDMI-Tx.
- Gigabit managed switch connected to rgmii.
- 2 channels balanced audio in, with 2 XLR connectors, with a 3.5mm socket connector nearby.
- 2 channels balanced audio out, with 2 XLR connectors, with a 3.5mm socket connector nearby.
- 4GiB RAM should be enough, only a few RGB888/8888 (UHD: 24.3/31.64MiB) buffers will be kept in flight: 3 for display, max 3 (shared with display) for NV12 conversion. Then there might be 2s worth of NV12 buffers, so 25-30frames times max 2seconds for forwards and back references at 12.15/15.82MiB per frame: ((6 * 3840*2160*4) + (60 * 3840*2160*2))/ 1024.0 / 1024.0 / 1024.0 = 1.112GiB.
- 16GiB eMMC should be enough for the fs.
- SD-Card slot.
- Usb connected uart with like a CP210x/FT23x.

Nice to have:
- nvme storage.
- Panel for status display, perhaps touch, perhaps some buttons to handle a menu system, in which case a touchscreen is superfluous and the panel can be better protected.
- Internal battery
- Phantom power on the XLR inputs.
