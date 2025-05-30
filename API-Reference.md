This is the API reference for the LUMP Device Builder Library. It documents only the public interfaces. For comprehensive details about the library, please refer to the source code.

> [!NOTE]
> Some parts have been simplified for ease of understanding, so the source code may look a bit different.

# Main classes

## LumpDevice

LUMP device class.

### Constructors

#### LumpDevice()

Create a device.

```cpp
template <typename T>
LumpDevice<T>::LumpDevice(
    T *uart,
    uint8_t rxPin,
    uint8_t txPin,
    uint8_t type,
    uint32_t speed,
    LumpMode *modes,
    uint8_t numModes,
    uint8_t view        = LUMP_VIEW_ALL,
    uint32_t fwVersion  = 10000000,
    uint32_t hwVersion  = 10000000,
    bool detectHostType = true
);
```

- **Parameters**

  - `T`: Type of the serial interface (usually `HardwareSerial`).
  - `uart`: Serial interface used for UART communication (e.g., `Serial0`, `Serial1`).
  - `rxPin`: RX pin number of the serial interface.
  - `txPin`: TX pin number of the serial interface.
  - `type`: Device type.
  - `speed`: Communication speed.
  - `modes`: Device modes (must be an array of `LumpMode`).
  - `numModes`: Number of modes.

    - For SPIKE Hub: `[1..16]`
    - For EV3: `[1..8]`

      Modes beyond the limit will be ignored.

  - `view`: Number of modes to show in view and data log (default: `LUMP_VIEW_ALL`).
    - Valid range: `[1..16]`.
    - Set to `LUMP_VIEW_ALL` to show all modes.
  - `fwVersion`: Firmware version (default: `10000000`).
    - Valid range: `[10000000..99999999]`.
    - The value `10000000` represents v1.0.00.0000.
  - `hwVersion`: Hardware version (default: `10000000`).
    - Valid range: `[10000000..99999999]`.
    - The value `10000000` represents v1.0.00.0000.
  - `detectHostType`: Whether to enable automatic host type detection (default: `true`).
    - Set to `false` if handshake consistently fails.

### Member functions

#### begin()

Starts the device.

```cpp
void begin();
```

#### end()

Finishes the device.

```cpp
void end();
```

#### run()

Runs the device.

```cpp
void run();
```

#### state()

Gets the device state.

```cpp
LumpDeviceState state();
```

- **Return**: Device state.

#### mode()

Gets the device mode.

```cpp
uint8_t mode();
```

- **Return**: Device mode.

#### isCommunicating()

Checks if the device is in communication phase.

```cpp
bool isCommunicating();
```

- **Return**
  - `true`: The device is in communication phase.
  - `false`: Otherwise.

#### hasNack()

Checks for a newly received NACK.

```cpp
bool hasNack();
```

- **Return**
  - `true`: A newly received NACK is available.
  - `false`: Otherwise.

> [!NOTE]
> This function automatically clears the flag after checking.

#### clearCmdWriteData()

Clears the command write data.

```cpp
void clearCmdWriteData();
```

#### hasCmdWriteData()

Checks for a newly received command write data.

```cpp
bool hasCmdWriteData();
```

- **Return**
  - `true`: A newly received command write data is available.
  - `false`: Otherwise.

> [!NOTE]
> This function automatically clears the flag after checking.

#### readCmdWriteData()

Reads the command write data.

```cpp
template <typename U>
U *readCmdWriteData();
```

- **Parameters**
  - `U`: Type of the command write data.
- **Return**
  - `U*`: Pointer to the command write data array.

#### clearDataMsg()

Clears the data message for the specified mode.

```cpp
void clearDataMsg(uint8_t mode);
```

- **Parameters**
  - `mode`: Mode number.

#### hasDataMsg()

Checks for a newly received data message for the specified mode.

```cpp
bool hasDataMsg(uint8_t mode);
```

- **Parameters**
  - `mode`: Mode number.
- **Return**
  - `true`: A newly received data message is available.
  - `false`: Otherwise.

#### readDataMsg()

Reads the data message of the specified mode.

```cpp
template <typename U>
U *readDataMsg(uint8_t mode);
```

- **Parameters**
  - `U`: Type of the data.
  - `mode`: Mode number.
- **Return**
  - `U*`: Pointer to the the data message array if the `mode` is valid and the data message is available.
  - `nullptr`: Otherwise.

#### send()

- Sends a data value of the specified type.

  ```cpp
  template <typename U>
  void send(U data);
  ```

  - **Parameters**
    - `U`: Type of the data.
    - `data`: A data value.

- Sends a data value of the specified type for a specific mode.

  ```cpp
  template <typename U>
  void send(U data, uint8_t mode);
  ```

  - **Parameters**
    - `U`: Type of the data.
    - `data`: A data value.
    - `mode`: Mode number.

- Sends a data array of the specified type.

  ```cpp
  template <typename U>
  void send(U *data, uint8_t num);

  template <typename U, size_t N>
  void send(U (*data)[N], uint8_t num);
  ```

  - **Parameters**
    - `U`: Type of the data.
    - `N`: Size of the data array.
    - `data`: Pointer to the data array.
    - `num`: Number of data in the data array.

- Sends a data array of the specified type for a specific mode.

  ```cpp
  template <typename U>
  void send(U *data, uint8_t num, uint8_t mode);

  template <typename U, size_t N>
  void send(U (*data)[N], uint8_t num, uint8_t mode);
  ```

  - **Parameters**
    - `U`: Type of the data.
    - `N`: Size of the data array.
    - `data`: Pointer to the data array.
    - `num`: Number of data in the data array.
    - `mode`: Mode number.

#### setWdtCallback()

Sets the watchdog timer callback functions.

```cpp
void setWdtCallback(void (*initWdtCallback)(), void (*feedWdtCallback)(), void (*deinitWdtCallback)());
```

- **Parameters**
  - `initWdtCallback`: Callback function to initialize the watchdog timer.
  - `feedWdtCallback`: Callback function to feed the watchdog timer.
  - `deinitWdtCallback`: Callback function to deinitialize the watchdog timer.

## LumpMode

Represents a mode of a LUMP device.

### Constructors

#### LumpMode()

Creates a mode.

```cpp
LumpMode::LumpMode(
  const char *name,
  uint8_t dataType,
  uint8_t numData,
  uint8_t figures,
  uint8_t decimals,
  const char *symbol = "",
  LumpValueSpan raw  = false,
  LumpValueSpan pct  = false,
  LumpValueSpan si   = false,
  uint8_t mapIn      = LUMP_INFO_MAPPING_NONE,
  uint8_t mapOut     = LUMP_INFO_MAPPING_NONE,
  bool power         = false,
  bool flagsInName   = false
);
```

- **Parameters**

  - `name`: Mode name.

    - Naming rules:

      - Must not be an empty string `""` or `nullptr`.
      - Must start with a letter (`A–Z`, `a–z`).

      If invalid, the name will be set to the string `"null"`.

    - Length limit (excluding null terminator):

      - If `power` parameter is `false`: `11` (default)
      - If `power` parameter is `true`: `5`

      Names exceeding the limit will be truncated.

  - `dataType`: Data type.
    - Possible values: `DATA8`, `DATA16`, `DATA32`, `DATAF`.
  - `numData`: Number of data.
    - The maximum depends on data type due to 32-byte payload limit:
      - `DATA8` (1 byte) : `[1..32]`
      - `DATA16` (2 bytes): `[1..16]`
      - `DATA32` (4 bytes): `[1..8]`
      - `DATAF` (4 bytes): `[1..8]`
  - `figures`: Number of characters shown in the view and datalog (including the decimal point).
    - Valid range: `[0..15]`
  - `decimals`: Number of decimals shown in view and data log.
    - Valid range: `[0..15]`
  - `symbol`: Symbol of the measurement unit (default: `""`).
    - Rules:
      - Set to empty string `""` or `nullptr` if not required.
      - Length limit (excluding null terminator): `4`
  - `raw`: Raw value span (default: `false`).
    - When set to `false`, this value span will not be provided to the host. The host will use the default range `[0, 1023]`.
  - `pct`: Percentage value span (default: `false`).
    - When set to `false`, this value span will not be provided to the host. The host will use the default range `[0, 100]`.
  - `si`: Scaled value span (default: `false`).
    - When set to `false`, this value span will not be provided to the host. The host will use the default range `[0, 1023]`.
  - `mapIn`: Mode mapping for input side (default: `LUMP_INFO_MAPPING_NONE`).
    - Possible values: `LUMP_INFO_MAPPING_NONE`, `LUMP_INFO_MAPPING_DIS`, `LUMP_INFO_MAPPING_REL`, `LUMP_INFO_MAPPING_ABS`.
    - Optionally bitwise OR-ed with: `LUMP_INFO_MAPPING_SUPPORT_FUNCTIONAL_MAPPING_2`, `LUMP_INFO_MAPPING_SUPPORT_NULL`.
  - `mapOut`: Mode mapping for output side (default: `LUMP_INFO_MAPPING_NONE`).
    - Possible values: `LUMP_INFO_MAPPING_NONE`, `LUMP_INFO_MAPPING_DIS`, `LUMP_INFO_MAPPING_REL`, `LUMP_INFO_MAPPING_ABS`.
    - Optionally bitwise OR-ed with: `LUMP_INFO_MAPPING_SUPPORT_FUNCTIONAL_MAPPING_2`, `LUMP_INFO_MAPPING_SUPPORT_NULL`.
  - `power`: Whether to enable constant power on SPIKE Hub pin 2 (default: `false`).
  - `flagsInName`: Whether the `name` parameter contains flags (default: `false`).
    - If set to `true`, flags can be added to the `name` parameter. In this case, the `power` parameter will be ignored.
    - The total length of name and flags must be exactly 13 (5 for name + 1 null terminator + 6 flags + 1 null terminator).
    - See: https://github.com/pybricks/technical-info/blob/88a708c/uart-protocol.md#info_name.

> [!CAUTION]
> When the `power` parameter is set to `true` in any mode, constant power on SPIKE Hub pin 2 is enabled across all modes.

## LumpValueSpan

Represents a value span for a mode.

### Constructors

#### LumpValueSpan()

- Creates a value span.

  ```cpp
  LumpValueSpan(float min, float max);
  ```

  - **Parameters**
    - `min`: Minimum value of the span.
    - `max`: Maximum value of the span.

- Creates an empty value span.

  ```cpp
  LumpValueSpan(bool isExist = false);
  ```

  - **Parameters**

    - `isExist`: Whether the value span exists (default: `false`).

  - **Note**: Used to allow the handshake process to skip sending value span information.

# Enumerations

## LumpDeviceState

Represents the state of a LUMP device.

```cpp
enum class LumpDeviceState : uint8_t;
```

**Values**

- **Initialization phase**
  - `InitWdt`: Initializing the watchdog timer.
  - `Reset`: Reseting the device.
- **Handshake phase**
  - `InitAutoId`: Initializing the AutoID.
  - `WaitingAutoId`: Waiting for the AutoID.
  - `InitUart`: Initializing the UART.
  - `WaitingUartInit`: Waiting for the UART initialization.
  - `SendingType`: Sending the device type.
  - `SendingModes`: Sending the numbers of modes and views.
  - `SendingSpeed`: Sending the communication speed.
  - `SendingVersion`: Sending the firmware and hardware version.
  - `SendingName`: Sending the mode name and flags.
  - `SendingValueSpans`: Sending the value spans.
  - `SendingSymbol`: Sending the symbol.
  - `SendingMapping`: Sending the mode mapping.
  - `SendingFormat`: Sending the data format.
  - `InterModePause`: Inter-mode pause.
  - `SendingAck`: Sending an ACK.
  - `WaitingAckReply`: Waiting for the ACK reply.
  - `SwitchingUartSpeed`: Switching UART to the communication speed.
- **Communication phase**
  - `InitMode`: Initializing the mode.
  - `Communicating`: Communicating with the host.
  - `SendingNack`: Sending a NACK.

## lump_info_mapping_t

Mode mapping flags.

```cpp
typedef enum {...} lump_info_mapping_t;
```

**Values**

- `LUMP_INFO_MAPPING_NONE`: No flags are set.
- `LUMP_INFO_MAPPING_NA0`: N/A 0.
- `LUMP_INFO_MAPPING_NA1`: N/A 1.
- `LUMP_INFO_MAPPING_DIS`: DIS (Discrete [0, 1, 2, 3]).
- `LUMP_INFO_MAPPING_REL`: REL (Relative [-1..1]).
- `LUMP_INFO_MAPPING_ABS`: ABS (Absolute [min..max]).
- `LUMP_INFO_MAPPING_NA5`: N/A 5.
- `LUMP_INFO_MAPPING_SUPPORT_FUNCTIONAL_MAPPING_2`: Supports Functional Mapping 2.0+.
- `LUMP_INFO_MAPPING_SUPPORT_NULL`: Supports NULL value.

## lump_data_type_short_t

Short alias for LUMP data types.

```cpp
typedef enum {...} lump_data_type_short_t;
```

**Values**

- `DATA8`: 8-bit signed integer.
- `DATA16`: little-endian 16-bit signed integer.
- `DATA32`: little-endian 32-bit signed integer.
- `DATAF`: little-endian 32-bit floating point.

# Macros

## LUMP_NACK_TIMEOUT

LUMP NACK timeout thresholds (milliseconds).

```cpp
#define LUMP_NACK_TIMEOUT 1500
```

## LUMP_VIEW_ALL

Shows all modes in view and data log.

```cpp
#define LUMP_VIEW_ALL 255
```
