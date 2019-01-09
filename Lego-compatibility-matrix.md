The following combinations of operating system, Lego controller brick, and connection type have been tested.


## Lego Mindstorms EV3

| OS           | Connection | Status                     |
|--------------|------------|----------------------------|
| MacOS Sierra | USB        | doesn't work [1]           |
| MacOS Sierra | Bluetooth  | works                      |
| Windows 10   | USB        | works                      |
| Windows 10   | Bluetooth  | works [2]                  |
| Ubuntu 16.04 | USB        |                                 |
| Ubuntu 16.04 | Bluetooth  |                            |

[1] Mac USB

[2] To connect the EV3 via Bluetooth on Windows 10, you need to create a serial port for the Bluetooth connection. Go to Settings -> Bluetooth -> Other Bluetooth settings -> COM Ports -> Add... -> Outgoing (PC initiates the connection). Choose your EV3 under "Device that uses the COM port". Make sure that "Serial Port" is selected under "service".

Deutsch: Bluetooth- und andere Geräte -> Weitere Bluetooth-Optionen -> COM-Anschlüsse -> Hinzufügen -> Ausgehend (PC initiiert die Verbindung). Gerät, das den COM-Anschlus verwendet = EV3. Dienst = Serial Port.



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

