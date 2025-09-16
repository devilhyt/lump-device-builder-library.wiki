# RP2040

If the handshake consistently fails, try manually setting the RX pin to `INPUT` mode before calling `begin()`:

```cpp
void setup() {
  pinMode(RX_PIN, INPUT);
  device.begin();
}
```

# ATmega328/P

Disable the automatic host type detection feature by defining the `LUMP_HOST_DETECT_OFF` macro before including the library header:

```cpp
#define LUMP_HOST_DETECT_OFF
#include <LumpDeviceBuilder.h>
```

Reason:

During the handshake phase, to perform AutoID, the UART is required to:

- Ground the TX pin to indicate UART mode to the host.
- Enable RX to receive information from the host for automatic host type detection.

To achieve this, the library follows a simple sequence:

1. Initializes the UART.
2. Grounds the TX pin.

However, this sequence may not work on all MCUs due to hardware differences. For example, on the ATmega328/P, register manipulation is required to ground the TX pin after UART initialization.

Therefore, on such MCUs, automatic host type detection must be manually disabled to ensure proper operation.

# Renesas RA4M1

The selected serial interface must be initialized before calling `begin()` on LumpDevice.


```cpp
// Select a serial interface for device communication.
#define DEVICE_SERIAL Serial1
#define BAUDRATE 115200

...

void setup() {
  DEVICE_SERIAL.begin(BAUDRATE);
  device.begin();
}
```

Reason:

When initializing LumpDevice, the lump device builder library calls `HardwareSerial::end()` as a precaution to ensure the serial interface is closed before invoking `HardwareSerial::begin()`. 

However, the [arduinoCore-renesas library](https://github.com/arduino/ArduinoCore-renesas) does not enable [Renesas FSP](https://github.com/renesas/fsp)’s UART parameter checking by default, which includes safeguards (see [`SCI_UART_CFG_PARAM_CHECKING_ENABLE`](https://github.com/renesas/fsp/blob/ed247f90fb9bc390ebd36f1a0b7847b0ff44f322/ra/fsp/src/r_sci_uart/r_sci_uart.c#L489C6-L489C40)). Consequently, attempting to close an unopened serial interface can trigger an error.