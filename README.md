# Fenix Orbital

An open-source geometric watch face for **Garmin fēnix 8 AMOLED 47 mm (454 × 454)**, designed by [Veberes23](https://github.com/Veberes23) with [garmin-wf-builder](https://github.com/vvorth/garmin-wf-builder).

![Fenix Orbital preview with illustrative readings](media/preview.png)

Nine long lines form seven geometric arrangements over each minute. Every transition turns clockwise, the triangle returns at `:00`, and the central clock remains readable. The movement is inspired by the geometric loading screens of Destiny; the background artwork was drawn by Veberes23.

![One full minute of the line animation](media/animation.gif)

## Install

1. Download `ORBITAL-fenix847mm.prg` from the release.
2. Connect the watch to a computer using a USB data cable. On Windows it appears as an MTP device.
3. Copy the file into **Internal Storage/GARMIN/APPS**.
4. Disconnect the cable, then select **Fenix Orbital** from the watch-face list.

Updating uses the same application ID as earlier Orbital builds. Only the `fenix847mm` build is supplied; other devices have not been tested. This is a personal sideload release, not a Connect IQ Store listing.

## What it shows

- Digital time plus a filled diamond for hours, a hollow diamond for minutes and a circular seconds marker, all on the same 212 px orbit.
- Battery percentage and the watch's estimate of days remaining.
- Heart rate, Body Battery, recovery time and steps.
- Moon phase and illumination, sunrise and sunset, and a daylight arc.
- Weekday row, month and numeric date.
- Outdoor temperature, wind speed and bearing.
- Precipitation probabilities for three forecast hours and the daily forecast.

Readings on the watch come from Garmin APIs. An unavailable reading displays a dash or is hidden; the illustrative values in preview media are not used as watch data. Weather availability depends on Garmin's weather data and synchronization. No external weather account or API key is required.

## Colours

Open the watch's customization menu for Fenix Orbital:

| Setting | Changes |
| --- | --- |
| Accent Color | Icons, Moon, battery outline, wind arrow and daylight accents; eight choices |
| Data Color | Main clock, primary numeric readings and the three time markers; eight choices |
| Styles | Blue, monochrome, gold, violet or mint geometry |

Secondary captions keep their softer colour. The default settings preserve the original blue-and-white design. Colour settings are compiled into the native watch-face configuration resource; they do not require a subscription.

## Edit or build

### Official Garmin SDK

`native/` contains the generated Monkey C project, bitmap resources and font atlases. It can be rebuilt without the modified visual editor. Install Garmin's Connect IQ SDK and the `fenix847mm` device profile, then use your own developer signing key:

```sh
cd native
monkeyc -f monkey.jungle -d fenix847mm -o ORBITAL.prg -y /path/to/your/developer_key.der -r -w -l 3
```

Use `monkeyc.bat` on Windows if the SDK is not on `PATH`. The SDK, device definitions and signing key are not distributed here. Regenerate the native project after changing the YAML; editing the YAML alone does not update the files under `native/`.

### Visual source

`face.yaml` and `assets/` are the editable source. The release also includes a Studio ZIP. **Unmodified upstream garmin-wf-builder cannot yet build this design**: Orbital currently needs the embedded-PNG element and the `time.orbital_phase` / `time.orbital_transition` animation extensions. The native project and ready-to-install PRG are provided so this dependency does not prevent installation or rebuilding.

The accepted animation is preserved as implemented. The reusable image support and animation API are being prepared for upstream review; no upstream acceptance is claimed.

## Verification and limitations

- The design has been run on a physical fēnix 8 AMOLED 47 mm by its author.
- The published source is version **3.11.0**; it builds with Connect IQ SDK **9.3.0**.
- Measured application memory at build time: **31,291 / 131,072 bytes (23.9%)**. This is not a measurement of the graphics pool or battery life.
- Always-on display content is disabled in this design. The full design and motion are for the awake display; smooth animation stops while asleep.
- The artwork is deliberately dark and can look subtle on the watch.
- Battery consumption, long-term stability, and other watch models have not been benchmarked.
- Preview media use illustrative readings, not personal sensor history or location.

## Credits and licences

- Orbital design, source and original background: **Veberes23**, MIT; see [LICENSE](LICENSE).
- Generated framework/runtime code: **Andrey Latipov / garmin-wf-builder**, MIT; see [upstream notice](licenses/garmin-wf-builder-MIT.txt).
- Inter fonts: **The Inter Project Authors**, SIL OFL 1.1; see [Inter notice](licenses/Inter-OFL.txt).
- Barlow font: **The Barlow Project Authors**, SIL OFL 1.1; see [Barlow notice](licenses/Barlow-OFL.txt).
- Icon glyphs: Nerd Fonts Symbols font; its constituent licences and notices are preserved in [Nerd Fonts licence file](licenses/Nerd-Fonts-LICENSE.txt).

Third-party fonts retain their own licences. Garmin, fēnix and Destiny are trademarks of their respective owners; this is an independent community project.
