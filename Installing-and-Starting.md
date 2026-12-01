# Installing and starting

## Windows app

Open the [latest release](https://github.com/mgarnett02/MechForger/releases/latest) and download one of:

| File | What it is |
|---|---|
| `MechForger-Setup-x.y.z.exe` | **Installer (recommended).** Adds a Start menu shortcut and an uninstaller. Starts fastest. |
| `MechForger-x.y.z-win.zip` | No installation. Unzip it once to any folder and run `MechForger.exe`. Starts as quickly as the installed app. |
| `MechForger-Portable-x.y.z.exe` | A single file that runs without installing. It unpacks itself every time it starts, so it takes several seconds longer to open. |

MechForger is not code-signed, so the first time you run it Windows may show **"Windows protected your PC"**. Choose
**More info → Run anyway**.

## Web version

Open <https://mgarnett02.github.io/MechForger/> in any modern browser (Chrome, Edge, Firefox or Safari). Nothing to
install, and it works the same way as the app. The differences:

- **Saving and loading** use your browser's own file dialogs (in Chrome and Edge) or downloads (in other browsers).
- **Printing** uses your browser's print dialog, which has its own print preview and "Save as PDF".

## First start

Each time MechForger starts it asks two questions:

1. **Choose a tech level**: pick an era. The era sets which technology is available and the rules level (Introductory
   for 3025, Standard from 3050, and so on). Each era button shows its years, rules level and tech bases.
2. **Choose a unit type**: BattleMech, Combat Vehicle, Support Vehicle, Fighter, Spacecraft, Battle Armor, ProtoMech,
   Infantry or Emplacement / handheld.

The **Theme** control on the same screen switches between light, dark and your system's setting. MechForger remembers
your choice.

You can change the era or unit type at any time with **Change era / unit** at the top of the window. MechForger
remembers the design you were working on for each unit type, so switching back and forth does not lose your work.

Next: [The main window](The-Main-Window)
