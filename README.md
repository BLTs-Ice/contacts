# Contacts

<img src="docs/screenshot.png" width="270" alt="Contacts list sorted alphabetically">

A local vCard address book for Linux phones. Find people by name, company or number. Edit contact details, add photos and import vCards from other devices. Contacts works offline without a modem.

## Files and photos

Contacts stores one vCard per person under `~/.local/share/contacts/phone/`. It keeps unrecognized properties when editing a card and skips a repeated import of an existing name and numbers. Open a `.vcf` file, use **Import** or run `contacts import FILE...`.

Tap the portrait in the editor to choose a local JPEG, PNG or WebP. Saving embeds a square JPEG up to 320 × 320 in the vCard. The source image stays intact. Removing the portrait restores the initials or default avatar. Existing embedded JPEG, PNG and WebP images are supported. The reader never fetches a remote image.

## Optional applications

[Phone](https://github.com/BLTs-Ice/phone) and [Messages](https://github.com/BLTs-Ice/messages) read the same address book. Call and Message open the appropriate application over the session bus. Contacts has no direct dependency on a specific modem. The [provider guide](https://github.com/BLTs-Ice/phone/blob/main/docs/modems.md) covers porting the telephony service to another model.

The `org.omarchy.ContactsApp` service provides `Show`, `Add(number)` and `Edit(key)`. It preserves an unsaved edit if another application requests a different card. Phone can open an editor from its contact details page. The hardware integration was tested on an iPhone 8 Plus running Omarchy A.

## Build and install

Use a C++17 compiler, CMake 3.21 or newer, Qt 6 with Quick Controls, QML, Network, D-Bus, SVG, image formats and Qt Test. The [test workflow](.github/workflows/test.yml) lists the Arch Linux packages.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build -j2
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software ctest --test-dir build --output-on-failure
cmake --install build
```

For software-rendered labwc sessions, configure with `-DCONTACTS_DBUS_SOFTWARE=ON` so a D-Bus activation uses the same Qt Quick backend as the home screen.

## Try sample data

The demo uses a temporary directory. Run it in a separate session with no active telephony agent.

```sh
export CONTACTS_DIR="$(mktemp -d)"
./build/contacts import tools/demo.vcf
./build/contacts
```

## Language and appearance

[English](src/i18n/en.json) and [Turkish](src/i18n/tr.json) are embedded in the app. The language follows `~/.config/omarchy/language`. English is the fallback. For a new language, add the translated JSON next to these files and register it in [resources.qrc](src/resources.qrc). Preserve placeholders and plural categories. Run the catalog tests before submitting a change.

All three apps honor `PHONE_COUNTRY_CODE`. A Turkish system locale or the value `90` enables Turkish national number formatting. In other regions national numbers pass through as dialled. An explicit international prefix is preserved. Use the same setting for the agent and all three apps.

The [icon template](share/contacts.svg.tpl) follows the Omarchy palette. A package can place it at `$OMARCHY_PATH/icons/papercraft/contacts.svg.tpl` and in the corresponding Arcade directory. Per-user overrides live in `~/.config/omarchy/icons/<set>/`. Omarchy leaves an existing user SVG in place. Keep a backup of the stock [SVG](share/contacts.svg) when converting a local installation. Reinstalling Contacts preserves an existing theme link.

## Shortcuts

| Key | Action |
| --- | --- |
| `N`, `Ctrl+N` | Add a contact |
| `I` | Import a .vcf file |
| `/` | Search the contacts |
| `↑` `↓` | Pick a contact |
| `Enter` | Open it |
| `C` / `M` | Call or text the open contact |
| `E` | Edit the open contact |
| `Ctrl+S` | Save the contact being edited |
| `Esc` | Leave the field, or go back |
| `?`, `F1` | Show or hide the shortcuts |
| `Q`, `Ctrl+Q` | Quit |

## License

[MIT](LICENSE).
