# Real Steel Battalion Controller

Emusyne can play the Xbox's Steel Battalion games with a real Steel Battalion controller (Capcom, the 2002 or
2004 edition) plugged into your computer by USB. The game reads the real controller's buttons, switches, levers,
pedals, tuner dial and gear lever, and its lamps light on the real controller.

This is new and has not been tested on real hardware yet. It is in development builds after v0.1.0 and will be
in the next release. If you try it, please [tell us how it went](https://github.com/raddad772/emusyne/issues).

## What you need

- The controller: the three-block panel and its pedal unit, with the pedals plugged into the panel.
- An **Xbox-to-USB adapter cable**: a passive cable from the Xbox controller plug (or its breakaway connector) to
  a USB-A plug. Don't use an active "Xbox controller to PC" converter: it turns the controller into a PC gamepad,
  and Emusyne can't see it then.
- A USB port with full power: one on the computer itself or a powered hub, not a keyboard's port.

## Setup

### Windows

Windows has no driver for this controller. Give it the WinUSB driver with [Zadig](https://zadig.akeo.ie), once:

1. Plug in the controller.
2. Run Zadig and choose **Options > List All Devices**.
3. Pick the device whose USB ID reads **0A7B D000**. Its name may be "Unknown Device". Go by the USB ID, not the
   name: the wrong choice here can be your keyboard or mouse.
4. Pick **WinUSB** as the driver, then **Install Driver** (or **Replace Driver**).
5. Unplug the controller and plug it in again.

To undo it: in Device Manager, right-click the device, choose **Uninstall device**, tick **Delete the driver
software for this device**, then unplug the controller and plug it in again.

### macOS

Nothing to install. If you use a third-party Xbox controller driver (360Controller or similar), it may take the
controller first; turn it off while you play.

### Linux and the Steam Deck

Let your user account open the controller. Create `/etc/udev/rules.d/70-steel-battalion.rules` with this line:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="0a7b", ATTR{idProduct}=="d000", MODE="0660", TAG+="uaccess"
```

Then reload the rules and plug the controller in again:

```
sudo udevadm control --reload-rules
sudo udevadm trigger
```

The kernel's `xpad` driver also takes this controller; Emusyne sets it aside while it uses the controller and
gives it back after. On the Steam Deck, do this in Desktop Mode's terminal, and set a password with `passwd`
first if you haven't: `sudo` needs it.

## Playing with it

1. Start the Xbox. In the Xbox menu, open **Controllers and Peripherals** and put a **Steel Battalion Controller**
   on a controller port. In console mode, the same choice is on the Controllers page, under Ports.
2. Plug in the real controller, before or after, in any order. Emusyne looks for it every second, and you can
   unplug it and plug it in again at any time.
3. The **Steel Battalion Panel** opens (**View > Steel Battalion Panel** opens it again). Its menu bar shows the
   USB status; hover over it for details:
   - **real controller, N reports/s**: it works. The panel follows the real controller.
   - **searching**: Emusyne can't see the controller. Check the adapter and the USB port.
   - **found, cannot use it**: Emusyne sees it but can't open it. On Windows run Zadig (above), on Linux add the
     udev rule, or close the program or driver that has it.
   - **off**: this port doesn't use a real controller. Turn it on in the panel's **Real controller** menu.
   - **not in this build**: this Emusyne was built without USB support.

The panel's buttons and your bound keys still press the controller's buttons along with the real controller. The
real controller sets the toggle switches, tuner dial and gear lever.

## If something is wrong

Turn on **Real controller > Log raw reports** in the panel, play for a minute, then use **File > Save Bug Report**
and attach the zip to an [issue](https://github.com/raddad772/emusyne/issues). Say which control misbehaved and
how, which edition you have (green lamps 2002, blue lamps 2004) and which adapter you used. Turn the raw log off
again afterwards: it writes a lot.
