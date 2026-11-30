# Spark

A modern circuit simulator for Windows. Draw a circuit, run it, and see the voltages and
currents. Spark also has a lab bench (signal generator, power supply, scope, Bode analyser),
design calculators, and an Academy of hands-on lessons for learning electronics.

From 0.5.3, the **Breadboard** button lays your circuit out on a breadboard with a
step-by-step build list and a shopping list of real parts (2N3904, LM358, NE555…), and
*Check my real board* helps find the mistake when your built circuit doesn't work.

[![Watch the 37-second Spark video](media/spark-launch.jpg)](https://codprog111.github.io/Spark-releases/media/spark-launch.mp4)

*Click the picture to watch the 37-second video.*

Spark is **free to use** and **closed source**. This repository holds only the releases; the
source code is not public.

**Website: [sparkcircuits.com](https://sparkcircuits.com)**. No install needed to
[try Spark in your browser](https://sparkcircuits.com/app/).

## Download

**[Get Spark from the Microsoft Store](https://apps.microsoft.com/detail/9P9F6BTJGWQS)**
(recommended): signed by Microsoft, no SmartScreen warning, and it updates itself.

Or download it from the **[Releases](../../releases/latest)** page:

- `Spark-<version>-setup.exe`: the installer. Installs for your user only, no
  admin rights needed, and uninstalls from Windows' *Installed apps* list.
- `Spark-<version>-windows-x64.zip`: the portable version. Unzip anywhere and run `Spark.exe`.

Needs 64-bit Windows 10 or 11.

### "Windows protected your PC"

Spark isn't code-signed yet, so Windows SmartScreen may warn you the first time. Click
**More info → Run anyway**. Only do this for files downloaded from this page.

### Checking your download

Each release lists SHA-256 checksums in `Spark-<version>-SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\Spark-<version>-setup.exe
```

The hash should match the line for that file.

## Problems and ideas

The easiest way: click **Report issue** in the bottom-right corner of Spark (from 0.5.1). It fills in
the version, the messages and your circuit for you, and opens a new issue here.

Or open an [issue](../../issues) yourself. Please include the Spark version, what you did, and the
circuit file (`.spk` or `.cir`) if you can.

## License

Spark is free to use, including for commercial work. Redistributing, selling, modifying or
reverse engineering it is not allowed. See [LICENSE.txt](LICENSE.txt) for the full terms.
Spark is provided as is, without warranty: its results are simulations, so check a design
yourself before building it.

Spark uses open-source packages under their own licenses. They are listed with their full
texts in `THIRD-PARTY-LICENSES.html`, which comes with every download.
