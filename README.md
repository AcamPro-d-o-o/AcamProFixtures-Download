# AcamPro Fixtures - download

AcamPro Fixtures is a Mastercam 2027 add-in by ACAM PRO d.o.o. It places vises, chucks and step clamps from a fixture
library on the part, and you move them live until they sit where they do on the machine.

This page holds the installer, the user guide and a fixture library.

## Download

- **Setup, newest version:** [AcamPro-Fixtures-Setup.exe](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases/latest/download/AcamPro-Fixtures-Setup.exe)
- **User guide (PDF):** [English](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases/latest/download/AcamPro-Fixtures-User-Guide-EN.pdf) ·
  [Slovenščina](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases/latest/download/AcamPro-Fixtures-Navodila-SL.pdf) ·
  [Hrvatski](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases/latest/download/AcamPro-Fixtures-Upute-HR.pdf)
- **Fixture library:** [AcamPro-Fixtures-Library.zip](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases/latest/download/AcamPro-Fixtures-Library.zip) -
  24 more vises, chucks and step clamps ([how to add them](#fixture-library))
- **What is new, older versions:** [Releases](https://github.com/AcamPro-d-o-o/AcamProFixtures-Download/releases)

## Install

1. Close Mastercam.
2. Run the setup and confirm the administrator question. It installs the add-in into Mastercam 2027's shared folder
   and the fixture library `AcamPro Fixtures`. A newer setup updates an installed one in place; your library and
   settings stay.
   **Shared folder on a server** (`\\server\...`): run the setup on every PC. The library goes into the shared folder,
   the add-in into Mastercam's `chooks` folder on the PC (Mastercam 2027 cannot load it from a network path).
3. Start Mastercam and add the **AcamPro Fixtures** command to the ribbon (File > Options > Customize Ribbon,
   category Add-Ins).

The guide is also built into the add-in: press F1 in any of its windows.

## Fixture library

The setup brings four fixtures (VISE, VISE FIXED JAW, CLAMP, CHUCK 3 JAW). The library file adds 24 more: vises and
vises with a fixed jaw (Allmatic, Lang, Röhm, Schunk, 5th Axis and others), 3-, 4- and 6-jaw chucks, and step clamps.
To add them:

1. Download `AcamPro-Fixtures-Library.zip` (do not unpack it).
2. In AcamPro Fixtures, press **Import / export** under the library, then **Import...**, and choose the file.
3. Untick what you do not need and press **Import**. Fixtures you already have start unticked; tick one to replace
   yours.

## Licence

No separate licence is needed: AcamPro Fixtures runs with every Mastercam 2027 licence whose maintenance (Connect) is
active, with no end date. A licence
file (`.acamlic`) from ACAM PRO d.o.o. is installed in the add-in's Settings.

Contact: info@acampro.si · [https://www.mastercam.si](https://www.mastercam.si)
