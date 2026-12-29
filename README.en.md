<p align="center">
  <img src="bilder/banner-en.png" alt="Monetary Mind: Your finances belong to you. So does your data. No account with us, no middleman, no one reading along. The app’s “Today” page is shown in German." width="100%">
</p>

[Website](https://monetarymind.app/en/) · [Deutsch](README.md)

# Monetary Mind

A free household budget app for Windows, made for Germany. Budget book, contract folder and net worth overview in one place, with no ads and no telemetry.

**Your finances belong to you. So does your data.** No account with us, no middleman, no one reading along: your financial data is stored in an encrypted database on your own PC, not with the developer.

**[Download Monetary-Mind-Setup.exe](https://github.com/finflowly/monetarymind-releases/releases/latest/download/Monetary-Mind-Setup.exe)** (about 60 MB, 64-bit Windows)

The picture above shows the German interface, with an invented household.

## At a glance

| Fact | Monetary Mind 0.15.2 |
|---|---|
| **Price** | Free, no subscription, ads or user account |
| **System** | Windows, 64-bit |
| **Languages** | German and English |
| **Bank access** | Direct from many German banks (FinTS), read-only, optional |
| **File import** | CSV, Excel, CAMT.052 and CAMT.053 (also as ZIP), MT940 and SUPA |
| **Storage** | Encrypted database on your PC, no cloud run by the developer |
| **Licence** | Free to use, not open source |
| **Website** | [monetarymind.app](https://monetarymind.app/en/) |

## What it does

- Shows how much is left until your next payday, per day and per week.
- Adds up everything you still owe and tells you when the last instalment is due.
- Notices price increases and reminds you of cancellation deadlines.
- Works out what a large expense would change before you spend the money.
- Covers budgets, savings goals, invoices, net worth, donations, zakat, ma’aser and tithe.
- Takes transactions from your bank, from a file or typed in by hand. It cannot transfer money.

When you first start the app, you set a PIN or a password. The app asks for it at every start and locks itself after ten minutes without activity. If you remove the PIN in the settings, this lock is gone. The database key is tied to your Windows account, so someone with technical knowledge at your signed-in PC can get past the lock. So lock your PC when you leave it, and make regular backups.

## Installing

Windows will probably show a SmartScreen warning, because the installer does not carry a publisher certificate yet. Choose **More info**, then **Run anyway**, but only if you downloaded the file from this page. If Smart App Control is active on Windows 11, the app cannot currently be installed on that PC. Please don’t switch that protection off just for this app.

## What it connects to

Your bank, if you set it up. GitHub, to check for updates, which you can switch off. Rate services for currencies, securities and crypto, if you use them. The interface runs in Microsoft’s WebView2, which may send technical data to Microsoft. The app lists its connections under **Settings**.

## Questions

Write to [support@monetarymind.app](mailto:support@monetarymind.app) or [open an issue](https://github.com/finflowly/monetarymind-releases/issues/new/choose). Issues are public, so please leave out account numbers, statements and real amounts.

## Licence

Free to use, but not open source. This repository holds the finished versions, not the source code. The terms are in the app’s settings. The modified LGPL library lib-fints is available in the [source offer](https://github.com/finflowly/monetarymind-releases/releases/tag/lgpl-quellen).
