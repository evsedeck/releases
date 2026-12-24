# EVSEDeck 0.3.0

Find the connector that needs attention, open the relevant OCPP message and replay the events around it. [Watch the 20-second walkthrough](https://youtu.be/9FjyRLd-lN8).

- **Free** shows connector and fault counts in the virtual lab. Previous disconnected runs do not contribute to the active count.
- **Pro and Team** add live fault guidance and a guided capture review. Open **Sessions**, then **Why isn't it charging?** to inspect registration, authorization, station faults, pauses and outlet power changes. Replay stays local. The AI prompt is editable and requires a manual copy.
- **Pro and Team** can inspect SCUT battery workbooks and CSV exports. Runs with no absolute time reference stay separate from the station timeline.
- **Team** compares reported faults across unambiguous station model and firmware groups in OCPP 1.6 station archives.
- Manual Pro renewal checks retain previously covered builds. Incomplete Team updates cannot erase a known subscription end date.

The desktop interface supports 24 languages. [Plans and pricing](https://evsedeck.com/#plans) · [Refund policy](https://evsedeck.com/refunds)

## Choose a download

| Platform | File | Installation |
| --- | --- | --- |
| macOS 15 or later | [Universal ZIP](https://evsedeck.com/EVSEDeck-0.3.0-macOS.zip) | Unzip and drag EVSEDeck to Applications. Signed and notarized for Apple silicon and Intel. |
| Windows 11 | [x64 ZIP](https://evsedeck.com/EVSEDeck-0.3.0-windows-amd64.zip) or [ARM64 ZIP](https://evsedeck.com/EVSEDeck-0.3.0-windows-arm64.zip) | Requires Edge WebView2. The portable executables are unsigned. Verify the checksum, extract the ZIP and run EVSEDeck.exe. |
| Debian 13 or Ubuntu 24.04 | [x64 DEB](https://evsedeck.com/evsedeck_0.3.0_amd64.deb) | From the download folder run `sudo apt install ./evsedeck_0.3.0_amd64.deb`. Paid activation requires a Secret Service keyring. |

Verify your file with [SHA-256 checksums for all platforms](https://evsedeck.com/SHA256SUMS.txt).

EVSEDeck was tested using virtual stations. Results are diagnostic suggestions. Physical station testing and OCA certification have not been performed.

[Downloads](https://evsedeck.com/download) · [Guide](https://evsedeck.com/guide) · [Support](mailto:support@evsedeck.com)
