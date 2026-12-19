![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/fragglet/vanilla-utilities/ci.yml)
![Static Badge](https://img.shields.io/badge/OS-MS--DOS-red)
[![CodeFactor](https://www.codefactor.io/repository/github/fragglet/vanilla-utilities/badge)](https://www.codefactor.io/repository/github/fragglet/vanilla-utilities)
![GitHub License](https://img.shields.io/github/license/fragglet/vanilla-utilities)
![GitHub Release](https://img.shields.io/github/v/release/fragglet/vanilla-utilities)
![GitHub Downloads (all assets, latest release)](https://img.shields.io/github/downloads/fragglet/vanilla-utilities/latest/total)
![GitHub repo size](https://img.shields.io/github/repo-size/fragglet/vanilla-utilities)
[![GitHub Repo stars](https://img.shields.io/github/stars/fragglet/vanilla-utilities)](https://github.com/fragglet/vanilla-utilities/stargazers)

![vutils icon](vutils.png)

# The Vanilla Utilities

This is a collection of DOS utilities for interacting with Doom's external
driver APIs. Specifically it includes improved versions of Doom's network
drivers (IPXSETUP and SERSETUP) along with APIs for the
[network](https://doomwiki.org/wiki/Doom_networking_component#External_drivers),
[control](https://doomwiki.org/wiki/External_control_driver), and
[statistics](https://doomwiki.org/wiki/Statistics_driver) interfaces.

Design principles here are:

* **Composability** - it is possible to combine multiple tools and use them
  together.
* **Reusability** - the codebase has clearly-defined APIs for interacting
  with Doom's command line interfaces, so that making new tools is
  straightforward.

## Utilities

* **[udpsetup](man/udpsetup.md)** - network driver for Internet play over the
  UDP protocol. Multiple network stacks are supported including Winsock1,
  Winsock2 and the DOS MSClient stack. The protocol is the same as DOSbox's
  IPXNET protocol, so it can connect to DOSbox servers and play against
  emulated machines.
  [Example video](https://www.youtube.com/watch?v=1PLXPSP7ZBE).
* **[ipxsetup](man/ipxsetup.md)** - bugfixed and expanded version of the driver
  originally shipped with Doom. Supports the extensions from
  [xttl's version](https://github.com/AXDOOMER/ipxsetup_xttl) with further
  enhancements (not all players need specify the -dup or -player parameters).
* **[sersetup](man/sersetup.md)** - bugfixed and expanded version of the
  serial/modem driver originally included with Doom. Supports background
  answering, which allows the game to launch before the incoming call is
  received.
* **[parsetup](man/parsetup.md)** - parallel port network driver, derived from
  [the version from the idgames archive](https://www.doomworld.com/idgames/utils/serial/psetup11).
  Performance has been significantly improved.
* **[sirsetup](man/sirsetup.md)** - driver for running over a half-duplex
  serial infrared (SIR) link (aka IrDA), as commonly found on many late '90s
  laptops.
* **[metanet](man/metanet.md)** - networking driver that combines other
  networking drivers into a packet forwarding network. This allows you, for
  example, to build a a four player game from daisy-chaining null-modem cables.
* **[solo-net](man/solo-net.md)** - null/standalone network driver that starts
  a network game without any real connection. Replicates the `-solo-net`
  parameter found in many Doom source ports.
* **[analogjs](man/analogjs.md)** - PC joystick driver with analog control that
  is more precise than Doom's built in joystick support.
* **[replay](man/replay.md)** - demo replay tool that uses the external control
  API, so that demos can be "continued" by recording a new demo from an old
  one.
* **[statdump](man/statdump.md)** - external statistics driver that can write a
  text summary.
* **[vcommit](man/vcommit.md)** - adapter that converts a Doom network driver
  into a 3D Realms *COMMIT* driver, as used for *Duke Nukem 3D*, *Blood*,
  *Shadow Warrior* and various other games. This means that all of the above
  network drivers can also be used with those games.
  [Example video](https://youtu.be/4L5wVLp5wVE).
* **[vrottcom](man/vrottcom.md)** - adapter that converts a Doom network driver
  into a *Rise of the Triad* ROTTCOM driver. This means that all of the above
  network drivers can also be used with ROTT.
