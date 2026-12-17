# Gelka Support · 格卡使用帮助

Gelka turns every row of an Excel sheet into a swipeable card. This page covers common questions and how to get help.

格卡会把 Excel 的每一行变成可左右滑动的卡片。下面是常见问题与求助方式。

## Supported formats / 支持的格式

- `.xlsx` — Excel 2007+ workbook, multiple sheets supported.
- `.xlsm` — macro-enabled Excel workbook; macros are never executed or preserved. Export is a clean `.xlsx`.
- `.xls` — legacy BIFF5/BIFF8 workbook via the bundled libxls reader, multiple sheets supported.
- `.csv` — UTF-8 / UTF-16 / GB18030 / Windows-1252; comma, semicolon, or tab delimited.
- `.xlsb`, `.ods`, `.numbers` and other spreadsheet formats are not currently supported.
- Password-protected/encrypted files are not supported. Save an unencrypted `.xlsx` and import again.

## Free vs Pro / 免费版与 Pro

The core card experience is free: importing cards, swiping, browse/edit, adding/deleting records, smart phone/email/website/address links, and basic `.xlsx` export.

Gelka Pro is a one-time purchase (not a subscription) that unlocks:

- Multi-page PDF report export.
- Unlimited saved spreadsheets (Free keeps up to 3).
- Unlimited records per spreadsheet (Free keeps up to 200 per sheet).

Prices are shown in your local App Store currency. Restore purchases at any time from the Pro sheet or Settings with the same Apple Account.

## Common questions / 常见问题

**Can I use Gelka offline?**  
Yes. Importing, editing, exporting Excel and PDF all run on-device. Only the App Store purchase, restore, or opening a phone/e-mail/website/map link requires the respective system service or network.

**Where are my files stored?**  
In Gelka's private on-device storage. See the [Privacy Policy](https://github.com/sddzlsc/gelka-legal/blob/main/PRIVACY.md).

**A phone or e-mail button does nothing on my simulator.**  
The iOS Simulator has no Phone or Mail app. Website links open Safari and address links open Maps. On a real iPhone these hand off to the system apps.

**Why did a record not import?**  
Completely blank rows are skipped. The first non-empty row is treated as the header. If a workbook has several non-empty sheets, each becomes a separate item in your library.

**Why do formulas or formatting look different after export?**  
Export creates a new, clean spreadsheet from cell values (with styled headers, filters, column widths, numeric types, and hyperlinks). Original formulas, charts, images, merged cells and theme formatting are not written back.

**I bought Pro on another device. How do I restore it?**  
Open the Pro sheet (the "Pro" button on the home screen) or Settings → Gelka Pro, and tap "Restore purchases" using the same Apple Account.

**How do I request a refund?**  
Apple handles all App Store payments and refunds. Visit [reportaproblem.apple.com](https://reportaproblem.apple.com/).

**How do I delete my data?**  
Delete individual spreadsheets in the app with the ••• menu, or delete the app to remove its local library and preferences.

## Contact / 联系支持

Please report bugs or ask questions in the public issue tracker:

- [Open an issue](https://github.com/sddzlsc/gelka-legal/issues/new)
- [Existing issues](https://github.com/sddzlsc/gelka-legal/issues)

Include your iPhone/iPad model, iOS version, app version, the file type, and a screenshot or sample sheet when possible. Do not upload private or sensitive data to public issues.

隐私政策 / Privacy Policy: [PRIVACY.md](https://github.com/sddzlsc/gelka-legal/blob/main/PRIVACY.md)
