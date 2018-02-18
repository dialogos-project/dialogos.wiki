The following combinations of operating system, Lego controller brick, and connection type have been tested.

## Lego Mindstorms NXT

| OS           | Connection | Status                     |
|--------------|------------|----------------------------|
| MacOS Sierra | USB        | works                      |
| MacOS Sierra | Bluetooth  | works [1]                  |
| Windows 10   | USB        | works                      |
| Windows 10   | Bluetooth  | doesn't work; see [#41](https://github.com/coli-saar/dialogos/issues/41) |
| Ubuntu 16.04 | USB        | works [2]                  |
| Ubuntu 16.04 | Bluetooth  | doesn't work; see [#42](https://github.com/coli-saar/dialogos/issues/42) |

[1] You need a recent version of the NXT firmware to pair it with MacOS over Bluetooth.

[2] On Linux, you need [write access to your USB device](http://usb4java.org/faq.html). If you can't see your NXT brick after clicking on "Find NXT bricks", run DialogOS as root and see if that helps. If yes, you can configure Linux to give make your NXT readable and writable for everyone by creating a file ` /etc/udev/rules.d/99-userusbdevices.rules` with the following contents:

```
SUBSYSTEM=="usb",ATTR{idVendor}=="0694",ATTR{idProduct}=="0002",MODE="0666",GROUP="wheel"
```


## Lego Mindstorms EV3

(not implemented yet)
