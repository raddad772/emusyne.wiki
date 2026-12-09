# Light Gun

Emusyne emulates the light guns of two consoles:

- **Dreamcast:** the Dreamcast gun, for games such as The House of the Dead 2 and Confidential Mission.
- **Xbox:** a Mad Catz-style gun, for games such as The House of the Dead III.

Guns for other consoles (the NES Zapper, Super Scope, Menacer, Light Phaser, GunCon) aren't emulated yet.

You aim with your mouse, a finger on a touch screen, or a PC light gun that works as a mouse.

These features are in development builds from December 9, 2026, and will be in the next release.

## 1. Plug a light gun into the console

A light gun goes on a controller port in place of a controller. Start the game first: Emusyne remembers the choice
for that game, and other games keep their controllers.

The easiest way is to give the **mouse** a port (step 2): choosing a port for the mouse plugs a light gun in there.

Or plug one in directly:

- **Full GUI, Dreamcast:** the **Dreamcast** menu, **Configuration**, **Peripherals**: set **Maple port A** to
  **Dreamcast Light Gun**.
- **Full GUI, Xbox:** the **Xbox** menu, **Controllers and Peripherals**: set **Controller port 1** to **Xbox Light Gun**.
- **Console mode (both):** the **Controllers** page, **What is plugged in** section: set port 1 (Maple port A on the
  Dreamcast) to the light gun.

To go back, set the port to the controller again, or use **Reset to the default layout** there.

## 2. Aim with the mouse

**Full GUI:** Settings > Input, **Ports** section, **Mouse (light gun)**. **Console mode:** the **Controllers** page,
**Mouse (light gun)** row.

Pick the port the gun is on (for one player, port 1, or Maple port A on the Dreamcast):

- An empty port: the choice reads "(plugs in a light gun)" and does so.
- A port with a controller: the full GUI offers "(replaces the controller with a light gun)"; in console mode a
  **Replace ... with a light gun** row appears under the mouse row.

The mouse then aims only that port's gun. In other games the mouse aims nothing unless you set it there too.

## Controls

| Gun | Mouse | Keyboard | Gamepad |
|---|---|---|---|
| Aim | move the mouse over the picture | | |
| Trigger | left button | X | A |
| Reload (a shot off the screen) | right button | Z | X |
| Start | middle button | Enter | Start |
| B | | S | B |
| D-pad | | arrow keys | d-pad |

- **Reload:** most light gun games reload when you shoot off the screen. Right-click does that for you, and so does
  any click outside the game's picture.
- **Touch screens:** tap where you want to shoot.
- **Change the buttons:** Settings > Hotkeys, **Light Gun** (mouse buttons); the keyboard and gamepad buttons in the
  input mapping pages, like any controller's.
- **On-screen buttons:** **View > Virtual Light Gun 1** shows the gun's buttons in a window; clicks there press them
  and never shoot.

## PC light guns

Guns that work as a mouse (Sinden, Gun4IR, AimTrak, Wiimote setups and similar) work as above.

- Use a **windowed** or **borderless full-screen** window, so the gun's screen matches the picture.
- **White border:** Settings > Hotkeys, **Light Gun**, **White border** (Off, Thin, Medium, Thick). Sinden guns need
  it to find the screen. In console mode: Settings, **Light gun**, **White border**.
- Many guns send a **right-click** when you pull the trigger pointing off the screen: that is Emusyne's Reload, so
  reloading works without any setup.
- **Two guns** at once (two players) are not supported yet.

## If it doesn't work

- The crosshair doesn't move: check that the mouse is set to the port the gun is on (step 2).
- A Sinden gun can't find the screen: turn on the white border.
- Still stuck: **File > Save Bug Report**, and attach the zip to an [issue](https://github.com/raddad772/emusyne/issues).
