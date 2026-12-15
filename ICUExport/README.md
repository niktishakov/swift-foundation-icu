# ICUExport

A utility that upgrades the ICU version for the [swift-foundation-icu](https://github.com/swiftlang/swift-foundation-icu) repository.

## Usage

`icu-export` performs a merge between the existing `swift-foundation-icu` and the upgraded `ICU` repository to extract relevant files from each. To start, first clone the two repositories:

```bash
git clone https://github.com/apple-oss-distributions/ICU.git /path/to/ICU
git clone https://github.com/swiftlang/swift-foundation-icu.git /path/to/swift-foundation-icu
```

Run the utility:

```bash
swift run icu-export -i /path/to/ICU -s /path/to/swift-foundation-icu -o /output/path
```

`icu-export` will create a directory `SwiftFoundationICU` under `/output/path` that contains the newly updated ICU.

### Building the data with a subset of locales

`--locales` builds the ICU data file with only the listed locales:

```bash
swift run icu-export -i /path/to/ICU -s /path/to/swift-foundation-icu -o /output/path --locales en,es
```

Each listed locale keeps its regional locales (`en` keeps `en_GB`) and its parent locales. Root and `en_US_POSIX` are always kept. A locale that isn't kept falls back like a locale with no data does today: to its parent if that is kept, otherwise to ICU's default locale. `--drop-break-dictionaries` also removes the break dictionaries of the languages that aren't listed.

### Converter tables

The data file keeps only the converter tables Foundation can open: 67 of ICU's 197. Foundation opens a converter only for a `String.Encoding`, and CoreFoundation and `String.Encoding.ianaName` map each encoding to one ICU converter name, so no encoding uses the other tables. If a table in the list is missing from the ICU checkout, for example because an ICU update renamed it, ICUExport stops with an error. `--keep-all-converters` keeps every table, for code that opens converters through `_FoundationICU` directly.

ICUExport writes the filter to `icu-data-filter.json` in the output directory. Unless `--keep-all-converters` is used without `--locales`, remove the `build` directory in the ICU checkout first, since it may have been built with another filter.

—
### Known Limitations

Depending on the changes made to each ICU upgrade, `icu-export` may fail to apply the patches in `Sources/Patches`. In such cases, please manually apply the changes.
