# Ground Traffic Filter

Aircraft on the ground do not show on the radar.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest) · [Manual in PDF](manual/Ground-Traffic-Filter-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Ground-Traffic-Filter/total?label=downloads)

![Ground Traffic Filter](images/ground-filter.png)

## Install and use, in short

1. Download [`Ground-Traffic-Filter-Quick.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The first time, wait until it says **Ground Traffic Filter ready**, close and open it again. The aircraft on the ground no longer show on the radar.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Ground Traffic Filter** takes the aircraft on the ground off the radar, whether you have them or not. They are still visible on the ground radar.

### What it is for

- Keep the radar clean over the airport.
- When the aircraft you have lands, it disappears from the radar by itself.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Ground-Traffic-Filter-Quick.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Ground-Traffic-Filter-Setup.exe`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Ground-Traffic-Filter.zip`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Ground-Traffic-Filter.dll`](https://github.com/pmlgdfp/Ground-Traffic-Filter/releases/latest/download/Ground-Traffic-Filter.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Ground-Traffic-Filter-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Ground Traffic Filter** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Ground-Traffic-Filter-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Ground-Traffic-Filter-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Ground-Traffic-Filter.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way TopSky and EuroScope no longer draw aircraft from the flight plan alone, which appeared at the airport before take-off.

| File | Where | What to type |
|---|---|---|
| `TopSkySettingsLocal.txt` (TopSky folder) | At the top | `System_FPASD=0` |
| `General_TopSky.txt` (Settings folder) | Change the existing line | `m_ShowSimulatedData:0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Ground-Traffic-Filter.dll**.
3. Click **Ground Traffic Filter** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Ground-Traffic-Filter-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Ground-Traffic-Filter-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Ground Traffic Filter**, press **Unload** and delete the file. EuroScope goes back to what it was.

## On the radar

### Before and after

![Before and after](images/ground-filter-numbered.png)

| No. | What it is |
|---|---|
| **1** | Aircraft on the apron and taxiing, with the labels on top of each other. |
| **2** | Only what is in the air remains. |

## Step by step

### Using it

1. Open EuroScope. The first time, the plug-in prepares the sector file and says **Ground Traffic Filter ready**.
2. Close and open EuroScope. From then on nothing else is needed.

### What happens with an aircraft of yours

1. **Landing:** when it goes below 700 feet over the airport, it leaves the radar.
2. **On the ground:** below 40 knots, it goes by itself to GND. With no GND online, it is no longer yours.
3. **Taking off:** it appears on the radar at 700 feet.

### Keeping the aircraft after they land

1. Type `.LFRTERM` and press <kbd>Enter</kbd>. Again goes back to normal.

> [!NOTE]
> The existing `.ese` file is kept next to it, with `.before` at the end of the name. The quick one takes everything out again.

## Commands

| Command | What it does |
|---|---|
| `.LFRTERM` | Switches the automatic transfer at landing on or off. |

## If something goes wrong

| Problem | What to do |
|---|---|
| The aircraft on the ground still appear. | Close and open EuroScope. If the vACC sent a new sector, the plug-in prepares it when it opens: close and open once more. |
| It says that the sector has no **[RADAR]**. | That `.ese` file does not say where there is radar, and then EuroScope shows everything. It does not work with that sector. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Ground-Traffic-Filter/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Ground-Traffic-Filter
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
