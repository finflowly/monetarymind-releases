<p align="center">
  <img src="bilder/banner-en.png" alt="Monetary Mind: Your finances belong to you. So does your data. No account with us, no middleman, no one reading along uninvited. Next to it the app’s “Today” page." width="100%">
</p>

[Website](https://monetarymind.app/en/) · [Deutsch](README.md)

# Monetary Mind

A free household budget app for Windows, made for Germany. Budget book, contract folder and net worth overview in one place, with no ads and no telemetry.

**Your finances belong to you. So does your data.** No account with us, no middleman, no one reading along uninvited: your financial data is stored in an encrypted database on your own PC, not with the developer.

**[Download Monetary-Mind-Setup.exe](https://github.com/finflowly/monetarymind-releases/releases/latest/download/Monetary-Mind-Setup.exe)** (about 60 MB, 64-bit Windows)

The picture above shows an invented household.

## At a glance

| Fact | Monetary Mind 0.16.2 |
|---|---|
| **Price** | Free, no subscription, ads or user account |
| **System** | Windows, 64-bit |
| **Languages** | German and English |
| **Bank access** | Direct from many German banks (FinTS), read-only, optional |
| **File import** | CSV, Excel, CAMT.052 and CAMT.053 (also as ZIP), MT940, OFX, QFX and SUPA |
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
- Fills in the items behind Amazon payments and the shops behind PayPal payments, from files you download there yourself. The PayPal report is read only in German so far.

When you first start the app, you set a PIN or a password. The app asks for it at every start and locks itself after ten minutes without activity. If you remove the PIN in the settings, this lock is gone. The database key is tied to your Windows account, so someone with technical knowledge at your signed-in PC can get past the lock. So lock your PC when you leave it, and make regular backups.

## Installing

Windows will probably show a SmartScreen warning, because the installer does not carry a publisher certificate yet. Choose **More info**, then **Run anyway**, but only if you downloaded the file from this page. If Smart App Control is active on Windows 11, the app cannot currently be installed on that PC. Please don’t switch that protection off just for this app.

## What it connects to

Your bank, if you set it up. GitHub, to check for updates, which you can switch off. Rate services for currencies, securities and crypto, if you use them. The interface runs in Microsoft’s WebView2, which may send technical data to Microsoft. The app lists its connections under **Settings**.

An AI of your choice can read spending per month and category, budgets and current contracts without names, but only if you switch on the AI access. It cannot change anything. If that AI runs at a provider on the internet, these figures go to that provider, and they are not anonymous. The key for the access may be stored in readable form in the AI program. The app itself contains no AI and calls none.

## Questions

Write to [support@monetarymind.app](mailto:support@monetarymind.app) or [open an issue](https://github.com/finflowly/monetarymind-releases/issues/new/choose). Issues are public, so please leave out account numbers, statements and real amounts.

## Licence

Free to use, but not open source. This repository holds the finished versions, not the source code. The terms are in the app’s settings. The modified LGPL library lib-fints is available in the [source offer](https://github.com/finflowly/monetarymind-releases/releases/tag/lgpl-quellen).

Amazon, PayPal and other product and company names mentioned here may be trademarks of their respective owners. They are used only to describe features. Monetary Mind is independent and is neither offered nor endorsed by these companies.
