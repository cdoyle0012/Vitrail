<p align="center">
  <img src="images/vitrail.png" width="128" alt="Vitrail's icon: a clear glass V over panes of soft colored glass">
</p>

<h1 align="center">Vitrail</h1>

<p align="center">Frosted and liquid glass for Windows 11.</p>

<p align="center">
  <a href="https://github.com/cdoyle0012/Vitrail/releases/latest"><b>Download</b></a>
</p>

![Vitrail in motion](images/vitrail-demo.gif)

![Vitrail's Start panel over the Windows 11 wallpaper](images/start.png)

Vitrail gives the Windows 11 taskbar, Start, search and system panels a live glass
look: it blurs, bends and tints what is really behind it. It does this from the outside.
Nothing is injected into Explorer or any other program, and quitting Vitrail brings
back the normal look.

## What you get

- **Taskbar.** Glass pills, or one long bar, over the real taskbar. Your buttons, tray icons and other apps' items keep working.
- **Start.** Pinned apps, all apps, recent files and power, on the Win key or the Start button.
- **Search.** Apps, files, settings, quick sums and the web, with Alt+Space or Win+S.
- **Control center.** Wi-Fi and Ethernet, Bluetooth, focus sessions, volume and sound output, brightness for each monitor, media and shortcuts, with Win+A. You choose the tiles and their order.
- **Calendar and notifications**, with Win+N.
- **Explorer and Settings.** Blurred title bars and a matching border.

Every part can be switched off by itself.

| Floating tiles (True Glass) | One panel | Your own color |
| --- | --- | --- |
| ![Control center with separate clear glass tiles](images/true-glass.png) | ![Control center as one clear glass panel](images/control-center.png) | ![The same control center in purple glass](images/colors.png) |

The taskbar as pills, or as one long bar:

![The middle of the taskbar in a glass pill](images/taskbar-pills.png)

![The middle of the taskbar as one long glass bar](images/taskbar-full.png)

Search:

![The glass search bar](images/search.png)

## Make it yours

Seven presets, from frosted to clear: Liquid, Frost, Clear, Smoke, Tide, Milk and True
Glass. Sliders change blur, refraction, color fringe, tint, saturation, rim, roundness,
shadow and grain. Give any preset your own color, or let it follow your wallpaper or
Windows' accent color. Save your mix as a preset, and keep one look for light mode and
another for dark.

## Install

Needs Windows 11 on a 64-bit Intel or AMD PC.

1. Download `Vitrail-Setup.exe` from the [latest release](https://github.com/cdoyle0012/Vitrail/releases/latest).
2. Run it. It installs for your account only, without administrator rights.

Vitrail is not signed yet, so Windows may say "Windows protected your PC". Choose
**More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can
check your download first:

```powershell
Get-FileHash .\Vitrail-Setup.exe
```

**Update:** run the newer installer. Your settings stay.

**Remove:** Windows Settings, Apps, Installed apps, Vitrail. Your settings are kept
unless you tick the box.

## Privacy

Everything stays on your PC. There are no accounts or ads, and Vitrail does not report how you use it.

- Vitrail goes online for one thing only, and only if you turn on "Tell me about updates". Once a day it then asks GitHub for the number of the newest release. GitHub sees your internet address, as any website does. Nothing is downloaded by itself.
- To draw glass, Vitrail reads the picture on your screen. That picture is only used for drawing and is never saved or sent.
- It counts how often you open apps, files and settings pages, to put the ones you use first. That count is a file on your PC.
- It watches the keyboard only for its own shortcuts, and stores no key presses.
- A log for finding problems is in `%APPDATA%\Vitrail`. It leaves out search text, Wi-Fi passwords and file names.

## Accessibility

Every panel works with the keyboard alone and with screen readers such as Narrator.
Vitrail follows Windows' contrast themes and the "Animation effects" setting, and
calms down while energy saver is on.

## Good to know

- Glass does not show in screenshots or screen sharing. Use "Allow screenshots for 15 s" in Vitrail's settings.
- While a program running as administrator is in front, the Win key opens the normal Start menu.
- Brightness for an external monitor needs DDC/CI turned on in the monitor's own menu.
- Switching between Ethernet and Wi-Fi asks for administrator approval, and stays as you set it after you quit Vitrail.
- Wi-Fi networks are listed only if desktop apps may use your location. That is a Windows rule.
- Rotated monitors keep the normal taskbar.
- The blur in Explorer and Settings needs "Transparency effects" to be on in Windows.

## Something is wrong?

If you can't use your taskbar, press Ctrl+Shift+Esc and end Vitrail in Task Manager.
Everything goes back to normal.

To report a problem, press Win+R, run the line below, and copy the result into a
[new issue](https://github.com/cdoyle0012/Vitrail/issues/new/choose):

```
"%LOCALAPPDATA%\Programs\Vitrail\vitrail.exe" --check
```

## License

Vitrail is free to use at home and at work. It is not open source: this page holds the
downloads and the place to report problems, not the source code. See [LICENSE](LICENSE).
Parts made by others are listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).

Vitrail is not made by or connected to Microsoft.
