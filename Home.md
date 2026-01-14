# betterdate Wiki
Welcome to the BetterDate wiki!
## Home

**betterdate** is a real-time clock display for Linux that shows the current date, time with millisecond precision, and Unix epoch timestamp, all updating continuously in your terminal.

### Features
- ⏰ Real-time clock with millisecond precision
- 🕐 Both 24-hour (default) and 12-hour format support
- 📅 Displays Unix epoch timestamp
- 🖥️ Clean, in-place updating display (no scrolling)
- ⚡ Lightweight and efficient

### Platform Support
**Linux only** - Uses POSIX real-time functions (`clock_gettime`, `nanosleep`) optimized for Linux systems.

---

## Installation

### Quick Install (from source)

```bash
# Clone the repository
git clone https://github.com/ThatGuyCodes605/betterdate.git
cd betterdate

# Build and install
make
sudo make install
```

The program will be installed to `/usr/local/bin/betterdate`.

### Uninstall

```bash
cd betterdate
sudo make uninstall
```

---

## Usage

### Basic Usage

**24-hour format (default):**
```bash
betterdate
```

Output:
```
Epoch: 1737000000
Date: 14/01/2026  Time: 15:30:45.123
```

**12-hour format:**
```bash
betterdate -12
```

Output:
```
Epoch: 1737000000
Date: 14/01/2026  Time: 03:30:45.123 PM
```

### Exiting the Program
Press `Ctrl+C` to exit.

---

## How It Works

### Technical Details

**Time Retrieval:**
- Uses `clock_gettime()` with `CLOCK_REALTIME` for high-precision time
- Provides nanosecond resolution, displayed as milliseconds

**Display Method:**
- Uses ANSI escape codes to control terminal cursor
- `\033[?25l` - Hides cursor for cleaner display
- `\033[2A` - Moves cursor up 2 lines to redraw in place
- `\033[?25h` - Shows cursor again on exit
- Updates every 1 millisecond using `nanosleep()`

**Time Conversion:**
- Unix epoch: raw timestamp (seconds since January 1, 1970)
- Date formatting: `DD/MM/YYYY`
- 12-hour conversion handles midnight (0 → 12 AM) and noon (12 → 12 PM)

---

## Building from Source

### Prerequisites
- GCC or compatible C compiler
- Make
- Linux operating system
- POSIX-compliant C library

### Build Process

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ThatGuyCodes605/betterdate.git
   cd betterdate
   ```

2. **Compile:**
   ```bash
   make
   ```

3. **Test locally (without installing):**
   ```bash
   make run
   # or
   ./betterdate
   ```

4. **Install system-wide:**
   ```bash
   sudo make install
   ```

5. **Clean build files:**
   ```bash
   make clean
   ```

### Makefile Targets
- `make` or `make all` - Build the program
- `make install` - Install to `/usr/local/bin` (requires sudo)
- `make uninstall` - Remove from system (requires sudo)
- `make clean` - Remove build files
- `make run` - Build and run locally

---

## Troubleshooting

### Common Issues

**Problem: Command not found after installation**
- Ensure `/usr/local/bin` is in your PATH
- Check with: `echo $PATH`
- Add to PATH if needed: `export PATH=$PATH:/usr/local/bin`

**Problem: Permission denied during installation**
- Use `sudo make install` instead of `make install`

**Problem: Display flickering or not updating smoothly**
- Your terminal may not fully support ANSI escape codes
- Try a different terminal emulator (e.g., GNOME Terminal, Konsole, xterm)

**Problem: Compilation errors with `clock_gettime`**
- Ensure you're on a Linux system
- Check that you have the development libraries installed

**Problem: Time appears incorrect**
- Check your system time: `date`
- Verify timezone settings: `timedatectl`

---

## Contributing

### How to Contribute

1. **Fork the repository** on GitHub
2. **Create a feature branch:**
   ```bash
   git checkout -b feature-name
   ```
3. **Make your changes** and test thoroughly
4. **Commit your changes:**
   ```bash
   git commit -m "Add feature description"
   ```
5. **Push to your fork:**
   ```bash
   git push origin feature-name
   ```
6. **Submit a Pull Request** on GitHub

### Code Style Guidelines
- Use clear, descriptive variable names
- Add comments for complex logic
- Follow existing code formatting
- Test on Linux before submitting

### Reporting Bugs
Open an issue on GitHub with:
- Description of the problem
- Steps to reproduce
- Expected vs actual behavior
- System information (Linux distribution, kernel version)

### Feature Requests
Open an issue on GitHub describing:
- The feature you'd like to see
- Why it would be useful
- How you envision it working

---

## License

betterdate - Real-time clock display  
Copyright (C) 2026 ThatGuyCodes605

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

See the LICENSE file for details.