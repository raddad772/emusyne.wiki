# Microphone (Xbox)

Some Xbox games use a microphone: karaoke games, and games that take voice commands or voice chat through the
Xbox Communicator headset. Emusyne can plug an emulated microphone into an Xbox controller and feed it from your
computer's microphone.

The karaoke fix (Karaoke Revolution's 48 kHz request) is in development builds from December 9, 2026, and will be
in the next release.

## The devices

Both go into a controller's **expansion slot**, as on a real Xbox:

- **Xbox Karaoke Microphone**: the microphone sold with Karaoke Revolution. Use it for karaoke games.
- **Xbox Communicator**: the headset (microphone and earpiece). Use it for games with voice commands or chat. Karaoke
  Revolution accepts it too.

## 1. Check your microphone outside Emusyne

Open your system's sound settings (Windows: Settings > System > Sound > Input; macOS: System Settings > Sound >
Input; Linux: your desktop's sound settings), speak, and check that the input level moves. A microphone built into a
controller (a PS5 pad's, for example) works only if your system lists it as an input device.

## 2. Turn the microphone on in Emusyne

**Full GUI:** Settings > Audio > **Microphone and voice devices**.

**Console mode:** Settings > Audio, the **Microphone** heading.

- **Microphone on**: ticked. Off, no microphone is opened at all.
- **Mode**: **Hot mic** sends every sound to the game; use it for singing. **Push-to-talk** sends sound only while the
  Push to Talk hotkey is held.
- **Input**: your microphone, or System default.
- **Gain**: raise it if the game hears you too quietly.
- **Level**: speak and watch it move. If it doesn't, Emusyne isn't hearing your microphone: go back to step 1.
- **Recording indicator**: a red dot in the corner of the picture while a microphone sends sound to the game.

The **Microphone On/Off** hotkey switches the microphone at any time.

## 3. Plug the microphone into the Xbox

Start the game first: the choice is made on the running machine, and Emusyne remembers it for that game.

**Full GUI:** menu **Xbox > Controllers and Peripherals**. Under **Controller port 1**, set **Expansion slot A** to
**Xbox Karaoke Microphone** (or **Xbox Communicator**).

**Console mode:** the **Controllers** page, **What is plugged in** section: set **Controller port 1, Expansion slot A**
to **Xbox Karaoke Microphone** (or **Xbox Communicator**).

Use the slot of the controller you play with (port 1 for one player). Once something is plugged in, Settings > Audio
also lists it, with its own microphone (and, for the Communicator, earpiece) device choice.

## 4. Test it in the game

In Karaoke Revolution, go to **Training** or start a song, then sing or hum: the pitch arrow should follow your voice.
If the game says **"Microphone/Xbox Communicator not detected"**, check step 3: the microphone must be in an
expansion slot of a controller that is plugged in.

## Games

| Game | Device | Status |
|---|---|---|
| Karaoke Revolution | Karaoke Microphone or Communicator | Works (tested with a test tone; a real singer still to confirm) |
| Karaoke Revolution Party | Karaoke Microphone | Not tested yet |
| Xbox Music Mixer | Microphone | Not tested yet |
| Others with voice (Rainbow Six 3, Manhunt, Delta Force: Black Hawk Down, ...) | Communicator | Not tested yet |

## If it doesn't work

Use **File > Save Bug Report** and attach the zip to an [issue](https://github.com/raddad772/emusyne/issues). Say which
microphone you used, what the **Level** meter did in step 2, and what the game said.
