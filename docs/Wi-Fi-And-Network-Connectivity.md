# Wi-Fi and Network Connectivity on Agon

The Agon platform does not include a native TCP/IP stack in MOS or the VDP. Network connectivity is handled through external **ESP8266**-based modules running standard Espressif AT firmware (115200 bps, 8N1), connected via **UART1 (Port C)**.

There are two main hardware approaches depending on the module used and the availability of hardware flow control (**RTS/CTS**).

---

## 1. Standard Setup (Without RTS/CTS Flow Control)

This is the most common option for users employing plug-and-play hardware without additional modifications.

### Compatible Hardware
* **Olimex UEXT Wi-Fi Module** (commonly used on the Agon Light 2).
* **Generic ESP-01 / ESP-01S modules** connected to the UART1 `TX1` and `RX1` pins (at 3.3V logic levels).

*(Note: These modules do not expose the GPIO13/CTS or GPIO15/RTS pins on their standard headers, so data transfers rely on software delays to prevent UART buffer overflows).*

### Software and Network Configuration
1. **Connecting to the access point:** Use the [netman](https://github.com/nihirash/Agon-MOS-Tools/tree/main/esp8266/netman) tool (by copying `netman.bin` into `/mos/`) to initialize the ESP8266 module and associate it with your Wi-Fi network.
2. **Network applications:** Once connected, you can use existing clients such as **Telnet**, the **Snail** Gopher browser, and the collection of software-timed network utilities (`ping`, `ftp`, `get`, `ntpsync`, `ifconfig`, `nslookup`, `netstat`, etc.) available at [Radiotux/Agon-Software](https://github.com/Radiotux/Agon-Software).

---

## 2. Advanced Setup with Hardware Flow Control (RTS/CTS)

For intensive data transfers to the microSD card without packet loss, you can use ESP8266-family modules that expose the hardware flow control lines, managed directly through the eZ80's **Port C**.

### Compatible Hardware
* **ESP-12S** *(Recommended: integrates internal pull-up/pull-down resistors on EN, RST, GPIO0, GPIO2, and GPIO15)*.
* **ESP-12F / ESP-12E** *(Require external boot resistors if not mounted on an adapter board)*.
* **ESP-07 / ESP-07S** *(With external U.FL antenna connector)*.
* **ESP-12-based development boards** (NodeMCU / Wemos D1 Mini) operating strictly at **3.3V**.

### Wiring (Agon Port C ↔ ESP-12 / ESP-07)

All signals operate at **3.3V**. Disconnect the factory ESP-01S module if present to avoid electrical contention on `PC1`.

![Agon Light 2 to ESP-12S Wi-Fi Hardware Flow Control Wiring Diagram](https://github.com/Radiotux/agon-docs/blob/main/docs/images/Wiring-Diagram.jpeg)

| Agon GPIO Pin | eZ80 Function | Direction | ESP8266 Pin | ESP Function |
| :--- | :--- | :---: | :--- | :--- |
| **3.3V** | Power | $\rightarrow$ | **VCC** | 3.3V Power *(use a 100–470 µF decoupling capacitor)* |
| **GND** | Ground | $\leftrightarrow$ | **GND** | Ground |
| **PC0** | `TxD1` (UART1 TX) | $\rightarrow$ | **RXD** | UART0 RX |
| **PC1** | `RxD1` (UART1 RX) | $\leftarrow$ | **TXD** | UART0 TX |
| **PC2** | `/RTS1` (Output) | $\rightarrow$ | **GPIO13** | CTS *(Clear To Send, active low)* |
| **PC3** | `/CTS1` (Input) | $\leftarrow$ | **GPIO15** | RTS *(Request To Send, active low)* |

### Software with RTS/CTS Support
The [Radiotux/Agon-Tools](https://github.com/Radiotux/Agon-Tools/) repository provides native utilities specifically designed for this setup:

* **[wifi](https://github.com/Radiotux/Agon-Tools/tree/main/wifi):** Native interactive utility to scan networks and configure the Wi-Fi connection taking advantage of RTS/CTS flow control on UART1.
* **[ftp](https://github.com/Radiotux/Agon-Tools/tree/main/ftp):** Passive binary FTP client with active RTS/CTS flow control, batch transfers with wildcards (`*` and `?`), and high data integrity without artificial inter-byte delays.
* **[esp12-test](https://github.com/Radiotux/Agon-Tools/tree/main/esp12-test):** Diagnostic tool to verify the proper electrical and logical operation of the `/RTS1` and `/CTS1` signals.
