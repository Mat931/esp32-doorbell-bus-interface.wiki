This is a list of devices that were tested by other users and confirmed to be working with this project. If your ABB-Welcome device is connected via two wires (typically a and b) it is probably compatible.

| Model number    | Model                                      | Bus connection labels | Address length (bytes) | `three_byte_address` | Tested by |
|-----------------|--------------------------------------------|-----------------------|------------------------|----------------------|------|
| `Busch-Jaeger 83222 U-611` | Indoor video station            | a₁, b₁                | 2                      | `false`              | [fischmal](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/17#issuecomment-2931699596)|
| `ABB M22002-W-02`  | Audio handset indoor station               | a1, b1                | 3                      | `true`               | [zeratul021](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/17#issuecomment-2933075988) |
| `ABB M2231.-.`  | 4.3" Video hands-free indoor station       | a, b                  |                        |                      | [bladecell](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/12) |
| `ABB M2234.-.`  | Basic 4.3" video hands-free indoor station | a, b                  | 3                      | `true`               | Dylan |
| `ABB M22403-W`  | Video indoor station 4.3,T-loop            | a, b                  | 3                      | `true`               | [mikkelke](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/17#issuecomment-2934656253) |
| `WLI501B - M22401-W` |                                       | a, b                  | 3                      | `true`               | [sagitt](https://github.com/Mat931/esp32-doorbell-bus-interface/issues/25) |