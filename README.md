# Lithos Translate — downloads

**Live translation for your community.** One person speaks; Lithos Translate turns it
into several languages at once, puts the running text on a projector, and streams the
translated audio to phones over the building's WiFi. It runs on your own computer —
nothing leaves the room except the audio sent to the translation provider you choose.

**Private beta.** The installers are going to a small number of congregations before the
public release. To be one of them, email **support@lithos.community** with your congregation
and the languages you need — the installers come by reply, and a person to write to through
your first Sunday.

This repository holds only the **installers**. Once public, each release on the
[Releases page](../../releases/latest) ships:

| Platform | File | Notes |
|---|---|---|
| macOS (Apple silicon) | `lithos-translate-<version>-mac-arm64.dmg` | Signed and notarized — open the dmg, drag to Applications |
| Windows 10/11 | `lithos-translate-<version>-win-x64.exe` | Not yet code-signed: SmartScreen shows *"Windows protected your PC"* the first time — click **More info → Run anyway** |
| Linux (x64, arm64) | `lithos-translate-<version>-linux-*.AppImage` / `.tar.gz` | `chmod +x` the AppImage and run it |
| Headless / Docker | `ghcr.io/lithsec/lithos-translate` | Server-only build for a Pi or a VM |

The app updates itself from this repository once installed.

## Getting started

Setup guides, cost estimates, group classes, private groups and troubleshooting live at
**[translate.lithos.community/support](https://translate.lithos.community/support/)**.
You will need an API key from OpenAI or Google — the app bills nothing itself; the
provider bills per minute of translation (see the
[costs guide](https://translate.lithos.community/support/costs.html)).

## Support

Open an [issue](../../issues) here for installation problems, bugs, or questions.

## License

Free for churches, nonprofits, schools, and personal use under the
[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)
license. Commercial use — running it for a business, paid productions, or reselling it as
a service — requires a commercial license: open an issue to get in touch.
