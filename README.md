<p align="center">
  <img src="/images/SarsenSkywatch_Logo.png" alt="Sarsen Skywatch" width="337"/>
</p>

<h3 align="center">A desktop aircraft radar for the ESP32 Cheap Yellow Display</h3>
<p align="center">by <b>Sarsen3D</b> &middot; formerly RandumbRadar 2</p>

---

Sarsen Skywatch turns a Cheap Yellow Display (CYD) into a live radar of the aircraft flying around you. It uses the free OpenSky Network API to find aircraft, and draws them on a sweeping radar with their callsign, altitude and heading. Tap any aircraft to see its airline, route, aircraft type, speed and climb rate.

> [!NOTE]
> Coming from **RandumbRadar 2**? This is the same project, renamed with a new look and new features. Your settings carry over when you update.

## Features

- **Live radar** with a smooth sweep, altitude-coloured aircraft and fading trails.
- **Aircraft details**: tap a plane for airline, route, aircraft type, registration, altitude, speed, vertical speed and distance.
- **Custom range** from 5 to 500 km. The scan rate adjusts automatically to stay within OpenSky's free daily limit.
- **Web dashboard** on your phone or PC with live stats, customisation and settings.
- **Wireless updates**: install new firmware from the web dashboard, no USB cable needed.
- **Two screen types** supported: ILI9341 and ST7789.

## Parts list

- 3D printed case: [Sarsen3D on MakerWorld](https://makerworld.com/en/@RandumbPrints)
- Cheap Yellow Display (ESP32-2432S028R): [Amazon UK](https://www.amazon.co.uk/dp/B0CQX9Q68P). They're cheaper on AliExpress if you can wait.

## Building the case

1. Print the case while you wait for the parts to arrive.
2. Fit the CYD into the part called **Cradle**.
3. Slide the **Cradle** into the **Main Body**.
4. Press the **Bezel** into the **Outer Shell**. It's a tight fit and should click into place.
5. Use the flat uprights of the **Main Body** to guide the **Outer Shell** on. It's designed to leave as small a gap as possible in front of the screen without risking damage.

## Installing

> [!CAUTION]
> Flashing wipes anything else on the ESP32. Unplug any other ESP boards first so you don't pick the wrong COM port.

1. Connect the CYD to your PC with a USB cable.
2. Open the **[web installer](https://therandumbhero.github.io/SarsenSkywatch/)** in Chrome or Edge.
3. Choose the button for your screen type and follow the prompts. If you get a plain white screen afterwards, flash again with the other screen type.

## First setup

1. **Wi-Fi:** on first boot the device creates a Wi-Fi network called **SarsenSkywatch**. Connect to it on your phone or laptop and go to **192.168.77.1**. Choose your home Wi-Fi and enter the password. The device restarts and joins your network.
2. **Open the dashboard:** on your home Wi-Fi, go to **http://skywatch.local**. If that doesn't open, tap the settings button on the device, then **Network**, and use the IP address shown there.
3. **OpenSky login:** create a free account at [opensky-network.org](https://opensky-network.org/). On your account page, create an API client. It downloads a file containing your **Client ID** and **Client Secret**. On the dashboard, open **Settings**, paste them in and press **Save settings**. The first scan starts within a minute.

<p align="center">
  <img src="/images/OpenSky_Options.png" width="180" alt="OpenSky account page">
  <img src="/images/OpenSky_Creds.png" width="180" alt="OpenSky credentials">
  <img src="/images/Setting_OpenSky.png" width="180" alt="Entering credentials">
</p>

4. **Set your location:** open **Customise** on the dashboard and enter your latitude, longitude and range. The default is Heathrow Airport, so expect a lot of aircraft at first!

## Updating

From v2.2.0 onwards you can update without a cable:

1. Download the `.bin` file for your screen type from the [latest release](https://github.com/TheRandumbHero/SarsenSkywatch/releases/latest).
2. On the dashboard, open **Update**, choose the file and press **Install update**.

Your settings are kept. You can also update with the web installer at any time.

## Resetting Wi-Fi

Hold the **BOOT** button for 5 seconds. The device forgets its Wi-Fi details and starts the setup network again. All other settings are kept.

## Where the data comes from

- Aircraft positions: [OpenSky Network](https://opensky-network.org/)
- Aircraft details: [ADSB.lol](https://adsb.lol/)
- Routes and airlines: [ADSBDB](https://www.adsbdb.com/)

Routes are only available for scheduled airline flights. Private, military and training flights show "Route not available".

## Changelog

See [changelog.md](changelog.md) for what's new in each version.
