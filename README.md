# Touch Pad Keypad and Music Player

Turn 12 touch pads into a **keypad** (types letters into any text box) or a **music player** (plays 12 songs) on your Windows laptop.

An Arduino Nano reads a 12-channel capacitive touch sensor (HW-017, MPR121 chip) and sends the number of the touched pad over USB. A Python program on the laptop receives the number and either types a letter or plays a song.

You can follow this guide with no previous experience and no help.

---

## 1. What you need

| Item | Notes |
|---|---|
| Arduino Nano | With USB mini-B cable. Use a **data** cable, not a charge-only one |
| HW-017 touch sensor | 12-channel capacitive touch module, MPR121 chip |
| 12 touch pads | Bare wire ends, aluminium foil or copper tape, one for each sensor pin 0 to 11 |
| 5 jumper wires | For power and I2C (see wiring) |
| Windows laptop | Windows 10 or 11 |
| 12 song files | Only for music mode, named SUR0 to SUR11 |

## 2. How it works

```
 Finger -> touch pad -> HW-017 sensor --I2C--> Arduino Nano --USB--> Laptop
                                                                     |
                                                       Python program / exe
                                                     types a letter  OR  plays a song
```

1. When the Nano starts it waits 1 second and records the **initial value** of every pad (untouched).
2. A touched pad makes its sensor value **drop**. The Nano calculates `drop = initial value - current value`.
3. If the drop is bigger than **250** and the pad was free, the pad counts as **pressed** and the Nano sends its number **once**.
4. The pad counts as **released** only when the drop is smaller than **100** (the value is back near the initial value).
5. Holding a pad therefore sends one number. To send it again, release the pad and touch it again.

## 3. Wiring

| HW-017 pin | Arduino Nano pin |
|---|---|
| 3.3V (or VIN) | 3V3 |
| GND | GND |
| SDA | A4 |
| SCL | A5 |
| ADD | GND |
| IRQ | not connected |
| 0 to 11 | your touch pads |

Notes:
- Power the sensor from **3V3**, not 5V.
- ADD to GND sets the sensor address to 0x5A, which the code expects.
- Keep pad wires short and do not let them touch each other.

## 4. Software setup (do this once)

### 4.1 Arduino IDE and library
1. Install **Arduino IDE** from arduino.cc.
2. Open it, then **Sketch > Include Library > Manage Libraries**.
3. Search **Adafruit MPR121**, click **Install**, and accept **Install all** so Adafruit BusIO is installed too.

### 4.2 USB driver (only if the board does not appear)
Many Nano clones use a CH340 chip. If **Tools > Port** shows no COM port when the Nano is plugged in, install the CH340 driver and reconnect the board.

### 4.3 Python
1. Download Python from python.org/downloads.
2. In the installer, **tick "Add python.exe to PATH"** on the first screen, then click **Install Now**.
3. Close and reopen Command Prompt, and check with: `py --version`

### 4.4 Python libraries
Open Command Prompt and run:
```
py -m pip install pyserial pyautogui pygame
```

## 5. Test every part first

Tests make problems easy to find. In Arduino IDE open each sketch from the `arduino` folder, choose **Tools > Board > Arduino Nano** and the right **Port**, click **Upload**, and open **Tools > Serial Monitor** at **9600 baud**.

If upload fails with a bootloader error, try **Tools > Processor > ATmega328P (Old Bootloader)**.

| Test | Sketch | Expected result |
|---|---|---|
| 1. Sensor wiring | `i2c_scanner` | Prints `Found device at 0x5A` |
| 2. Pad readings | `sensor_test` | Prints `pad:drop` for all 12 pads. Untouched pads stay near 0. A touched pad shows a big positive number (about 400 to 570 in our tests) |

If Test 1 finds nothing, recheck SDA to A4, SCL to A5, 3.3V, GND and ADD to GND.

Test 2 is also how you tune the thresholds. Note the drop when a pad is touched and when it is free, then see section 9.

## 6. Upload the final sketch

1. Open `arduino/touch_pad_arduino/touch_pad_arduino.ino`.
2. Select **Arduino Nano** and the right port, then click **Upload**.
3. **Close the Serial Monitor.** Only one program can use the USB port at a time.

This one sketch works for both keypad mode and music mode.

## 7. Run the program

The program is a small window. It finds the Arduino's USB port by itself, shows a list so you can confirm the port, and has the 12 songs packed inside. Choose **one** of the two ways.

### Option A: use the ready exe (easiest for other people)
1. Upload the final sketch (section 6) to the Nano once.
2. Plug the Nano into the computer with the USB cable.
3. Double-click `TouchPadPlayer.exe`. No Python, no songs folder and no installs are needed.
4. In the window: check the **port** (it is selected for you, marked "probably your Arduino"), choose **Music** or **Keypad**, and press **Start**.
5. Wait 4 seconds without touching the pads, then touch a pad.

Windows SmartScreen may say "Windows protected your PC" because the exe is unsigned. Click **More info**, then **Run anyway**.

### How to make TouchPadPlayer.exe (once)
You need to do this once, on one computer that has Python installed.
1. Unzip this kit.
2. Double-click `build_exe.bat`. It installs the libraries and builds the exe (1 to 3 minutes).
3. `TouchPadPlayer.exe` appears in the same folder. It has all 12 songs inside it. Give that single file to anyone.

No Python on your computer? Upload this kit to a GitHub repository, open **Actions > Build exe > Run workflow**, and download `TouchPadPlayer` from the finished run. The workflow file is already in `.github/workflows`.

To use your own songs: replace the files in `songs` (keep the names `SUR0` to `SUR11`) and run `build_exe.bat` again. You can also put a `songs` folder next to the exe, and the exe will use that instead of the packed songs.

### Option B: run the Python file (no exe)
Double-click `run.bat`, or run `py touch_player_gui.py` in Command Prompt. A text-only version is `touch_player.py`.

### What you see in the window
1. **Port list:** every USB serial device is listed. The Arduino is selected automatically and the list refreshes by itself, so you can plug the cable in after opening the program. Use **Refresh** if you want to force it.
2. **Mode:** Music or Keypad.
3. **Start / Stop:** Start opens the port and waits 4 seconds for calibration. Stop releases the port.
4. **Messages:** problems appear as clear dialog boxes (for example, port busy or Arduino unplugged), never as a crash.

## 8. Using it

### Keypad mode
Click inside any text box (Notepad, a browser, a chat window) and touch the pads.

| Pad | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Key | q | w | e | r | t | y | u | i | o | p | [ | ] |

To change a letter, edit the `KEYS` line near the top of `touch_player.py`.

### Music mode
The 12 songs are already inside the exe. To change them, see section 7 (replace the files in `songs` and rebuild).

- Touch pad N to play `SUR N`.
- Touch another pad to switch to its song.
- Touch the same pad again while its song plays to stop it.

If File Explorer hides extensions, turn them on with **View > Show > File name extensions** to check the real names. The name must not be something like `SUR1.mp3.mp3`.

### Stopping
Press **Stop** or close the window. Run only **one** program at a time, because they all use the same USB port.

## 9. Adjusting sensitivity

At the top of `touch_pad_arduino.ino`:

```
const int TOUCH_DROP   = 250;
const int RELEASE_DROP = 100;
```

| Problem | Change |
|---|---|
| A light touch does not register | Lower `TOUCH_DROP` (for example 150) |
| Letters or songs repeat while holding | Raise `RELEASE_DROP` (for example 150) |
| Pads trigger by themselves | Raise `TOUCH_DROP`, shorten and separate the wires, and keep hands off during start-up |

Re-upload the sketch after any change. Keep `RELEASE_DROP` smaller than `TOUCH_DROP`.

## 10. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Test 1 finds nothing | Check SDA to A4, SCL to A5, 3.3V, GND, and ADD to GND |
| No COM port in Arduino IDE | Use a data USB cable and install the CH340 driver |
| "Could not open COMx" message | The Serial Monitor or another program is using the port. Close it and press Start again |
| Port list is empty | The cable is loose, or it is a charge-only cable. Plug it in and wait a few seconds |
| `pip is not recognized` | Use `py -m pip ...`, or reinstall Python with **Add python.exe to PATH** ticked |
| Nothing happens when touching | Wait 4 seconds after start, and make sure the final sketch is uploaded (not a test sketch) |
| Strange characters or numbers | Baud rate mismatch. The sketch and `BAUD` in the Python file must both be 9600 |
| Letters appear in the wrong window | Click the text box you want before touching the pads |
| `Song not found for pad N` | Check the file name, the folder, and the real file extension |
| Song does not play | Test the file in a normal player, or re-export it as a standard MP3 |
| Wrong pad numbers | Count the sensor pins again. Pin 0 is the first electrode pin |

## 11. Files in this kit

| File | What it is |
|---|---|
| `README.md` | This guide |
| `touch_player_gui.py` | The windowed program with the port list (this becomes the exe) |
| `touch_player.py` | Text-only version of the same program |
| `run.bat` | Installs libraries and runs the program |
| `build_exe.bat` | Builds `TouchPadPlayer.exe` with the songs inside |
| `.github/workflows/build-exe.yml` | Optional: builds the exe in the cloud on GitHub |
| `requirements.txt` | Python libraries needed |
| `arduino/i2c_scanner` | Test 1: finds the sensor |
| `arduino/sensor_test` | Test 2: shows the drop for every pad |
| `arduino/touch_pad_arduino` | Final sketch for the Nano |
| `songs/` | The 12 songs SUR0 to SUR11 (packed into the exe) |

## 12. Ideas to extend it
- Add a second MPR121 at address 0x5B (ADD to 3.3V) for 24 pads.
- Use an Arduino Leonardo or Pro Micro, which can act as a real USB keyboard without Python.
- Add a volume pad or an LCD showing the playing song.

## Credits
The sensor library is **Adafruit MPR121** (BSD license) by Limor Fried / Ladyada for Adafruit Industries. It is installed from Arduino Library Manager and is not included in this kit.
