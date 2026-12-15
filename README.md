# Cap Table and Exit Waterfall Tool

The Cap Table and Exit Waterfall Tool is a spreadsheet for Excel and Google Sheets. You build a cap table through as many rounds as you need (equity, pre-money and post-money SAFEs, convertible notes, options and warrants, anti-dilution) and then see who gets paid at exit, with liquidation preferences, participation, caps, seniority and unconverted convertibles. I built it as a working template and as a teaching tool, so every cell is open and every formula is documented, and you or your AI can edit anything.

This repository holds copies of the current workbooks. The latest version always lives at [hemrock.com/cap-table](https://www.hemrock.com/cap-table), where you can also copy it straight to Google Sheets. The same model runs in your browser as a [cap table builder](https://www.hemrock.com/cap-table/build) and an [exit waterfall builder](https://www.hemrock.com/waterfall/build).

I don't take issues or pull requests here anymore. If you have a question or a fix, [get in touch](https://www.hemrock.com/contact).

## What's in this repository

- `Cap Table and Exit Waterfall Tool, by Hemrock.xlsx`: the current workbook (v3.5.4). It replaces both the 2019 cap table workbook and the separate exit waterfall workbook that used to be here. Earlier versions are still in this repository's history.
- `Venture Valuation Tool, by Hemrock.xlsx`: the current Venture Valuation Tool (v1.1.2), which works out probability-weighted proceeds, IRRs and multiples for an investment from graduation rates, valuations and dilution. The latest version lives at [hemrock.com/venture-valuation-tool](https://www.hemrock.com/venture-valuation-tool).

The sheets you'll use most in the cap table workbook:

- `Cap Table`: the main cap table. Add a round by copying a round block to the right.
- `Cap Table, with Anti Dilution`: the same cap table with full ratchet and weighted average protection, set per investor.
- `Cap Table, Issuing Equity`, `Issuing Options` and `Converting SAFEs and Notes`: each mechanic on its own, with notes on every line.
- `Exit Waterfall`: how proceeds split across share classes at exit.
- `Exit Waterfall, with Convertibles`: the waterfall for an exit before SAFEs and notes convert.

Some cap table calculations are circular, so turn on iterative calculation if Excel or Sheets warns about a circular reference.

If you want the reasoning behind the math, I've written up [how SAFEs and convertible notes convert](https://www.hemrock.com/docs/convertibles) and [how exit waterfalls split proceeds](https://www.hemrock.com/docs/waterfall).

## License

Both workbooks are open source under the [Apache License 2.0](LICENSE). You can use them, change them, share them and build them into commercial work. [hemrock.com/license](https://www.hemrock.com/license) explains how that works alongside pay what you want. Versions in this repository's history from before 2026 were released under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 license.

Thanks to everyone who starred, forked and sent fixes over the years.
