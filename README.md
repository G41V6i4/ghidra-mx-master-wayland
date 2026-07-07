# Ghidra MX Master Wayland Support

A Ghidra script that restores Logitech MX Master side buttons and horizontal scroll support on Wayland.

## Features

- Back button → Previous Location in History
- Forward button → Next Location in History
- Horizontal wheel → Horizontal scrolling
- Works on Wayland
- Tested with Ghidra 12.1.2

## Environment

- OS: Linux (Wayland)
- Ghidra: 12.1.2
- Java: Temurin JDK 25
- Mouse: Logitech MX Master

## Installation

1. Copy `MXBackForward.java` into your Ghidra script directory.

2. Open:

```
Window → Script Manager
```

3. Add your script directory if necessary.

4. Run `MXBackForward.java`.

The listener remains active until Ghidra exits.

## Button Mapping

| Physical Input | Ghidra MouseEvent | Action |
|---------------|-------------------|--------|
| Side Back | 6 | Previous Location |
| Side Forward | 7 | Next Location |
| Horizontal Wheel Left | 4 | Horizontal Scroll Left |
| Horizontal Wheel Right | 5 | Horizontal Scroll Right |

## Notes

Under Wayland, Java/Ghidra reports mouse buttons differently from `xev`.

For example:

| xev | Ghidra |
|-----|--------|
| Side Back (Button 8) | Button 6 |
| Side Forward (Button 9) | Button 7 |
| Horizontal Wheel Left (Button 6) | Button 4 |
| Horizontal Wheel Right (Button 7) | Button 5 |

This script translates those events into the expected Ghidra navigation and scrolling behavior.

## License

MIT License

Copyright (c) 2026 Gangia

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
