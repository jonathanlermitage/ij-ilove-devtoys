# I Love DevToys Change Log

## 1.15.1 (2026/12/10)
* dependencies upgrade.

## 1.15.0 (2026/10/28)
* remember the last selected tool when opening the DevToys tool window. This information is saved at the project's level. You can disable this behavior by adding `devtoys.prevToolSelection.enable=false` in `Help` | `Edit Custom Properties...`.

## 1.14.1 (2026/10/25)
* fix [#5](https://github.com/jonathanlermitage/ij-ilove-devtoys/issues/18): Bencode strings are not encoded correctly.
* fix compatibility with IntelliJ 2026.3 Beta when using various JSON tools. 

## 1.14.0 (2026/10/21)
* the Base64 tool can now encode and decode multiple values when a separator has been set.
* dependencies upgrade.

## 1.13.1 (2026/09/17)
* add `Path converter` tool. Thx to contributor [Javaru](https://github.com/Javaru).
* dependencies upgrade.

## 1.12.0 (2026/07/20)
* important code rework. Tool panels are now lazy loaded, which significantly speeds up their initial loading.
* dependencies upgrade.

## 1.11.4 (2026/06/05)
* fix usage of JetBrains removed APIs, fixing the compatibility with future IDEs (2026.2+).

## 1.11.3 (2026/04/08)
* update the Privacy Policy. A minimal set of anonymous data is now collected and is retained for a maximum of 31 days. This data is used to determine which versions of the IDEs are in use and to assess whether it is worthwhile to continue supporting older IDE versions. The data is never shared with anyone else. [Click here](https://github.com/jonathanlermitage/ij-ilove-devtoys/blob/master/PRIVACY.md) to view the full description and learn how to disable data collection.

## 1.11.2 (2026/03/27)
* dependencies upgrade.
* optimize icons with SVGO.

## 1.11.1 (2025/10/21)
* dependencies upgrade.

## 1.11.0 (2024/06/14)
* integrate the new IDE [Exception Analyzer](https://plugins.jetbrains.com/docs/marketplace/exception-analyzer.html). This is an easy way to report plugin exceptions from IntelliJ Platform-based products to plugin developers right on JetBrains Marketplace, instead of opening an issue on the plugin's GitHub repository.
* dependencies upgrade.

## 1.10.2 (2024/01/09)
* rework tool window icon.

## 1.10.1 (2024/01/05)
* remove the timezone filter from the `Timestamp converter` tool, replaced by the Speed Search functionality introduced in previous plugin version.

## 1.10.0 (2023/11/08)
* install the **Speed Search** functionality, [similar to Speed Search for Tool Windows](https://www.jetbrains.com/help/idea/speed-search-in-the-tool-windows.html) for various selectors: *DevToys* tool selector, *Fake Data generator* type and locale selectors, *Timestamp converter* timezone selector. Click on the selector, type text, and the selection moves to the first item that matches the specified string. This is very useful for selectors with many items.
* fix compatibility with future IDEs. 
* dependencies upgrade.

## 1.9.1 (2023/09/10)
* fix rendering of `uz` (Asia/Samarkand, Asia/Tashkent) and `ve` (America/Caracas) flags.
* dependencies upgrade.

## 1.9.0 (2023/04/07)
* add Password hash verifier tool. Thx to contributor **kpouer**.
* dependencies upgrade.

## 1.8.0 (2023/03/15)
* add BCrypt (2A, 2B, 2Y) to Hash tool. Thx to contributor **kpouer**.
* dependencies upgrade.

## 1.7.1 (2023/02/18)
* fix Data Faker tool: remove scientific names attached to animal names since there was to link between them (both were random).
* Data Faker tool now tries to produce unique and sorted items.
* dependencies upgrade.

## 1.7.0 (2023/01/21)
* add HMAC tool.
* add Lines merging tool: add the lines of B to A if they're new.
* add Lines subtract tool: remove the lines of B from A.

## 1.6.0 (2023/01/07)
* fix some bugs with Timestamp tool. 
* Timestamp tool now supports epoch in milliseconds.
* add IBAN to Data Faker tool.

## 1.5.0 (2022/12/17)
* add [zxcvbn](https://github.com/nulab/zxcvbn4j) Password strength evaluator.
* add more locales to the Data Faker tools.
* dependencies upgrade: fix Data Faker tools for some non-English locales.

## 1.4.0 (2022/11/17)
* improve Cron parser tool.
* add JSON support to (un)Escaper tool.
* minor code rework.

## 1.3.0 (2022/11/11)
* add ASCII <> HEX tool. Thx to contributor **kpouer**.
* add (un)Escaper tool.
* add Cron parser tool.
* add JSON to String tool.
* add Properties to YAML tool (including Spring profiles support).
* rework tools ordering.
* hopefully fix TextAreas unwanted resizing.
* various UI improvements.
* dependencies upgrade.

## 1.2.0 (2022/11/01)
* add BENCODE <> JSON tool. Thx to contributor **kpouer**.
* add Timestamp tool.
* add Data Faker tool.
* add Set Diff tool: it tells if two files have the same lines but in any order.

## 1.1.0 (2022/10/23)
* reworked icon renderer and improved quality of tool icons.

## 1.0.0 (2022/10/21)
* first stable release 🎉.
* add Base64 tool.
* add Hash (md5, sha1, sha256, sha384, sha512) tool.
* add JSON <> YAML tool.
* add Lorem Ipsum tool.
* add URL tool.
* add UUID tool.
