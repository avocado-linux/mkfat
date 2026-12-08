# mkfat

## 0.4.1

* Security
  * Updated `serde_json` from 1.0.141 to 1.0.157 for `RUSTSEC-2026-0649` and `RUSTSEC-2026-0650`, and `rustix` from 1.0.8 to 1.1.6 for `RUSTSEC-2026-0486`. [mkfat#5](https://github.com/avocado-linux/mkfat/pull/5)
* Enhancements
  * Added weekly `cargo audit` runs and checks on pull requests and pushes to `main`. [mkfat#4](https://github.com/avocado-linux/mkfat/pull/4)

## 0.4.0

* Enhancements
  * Changed `--fat-type` to `--variant`
  * Updated variants to `fat12|fat16|fat32`
  * Added support for parsing variant from `<manifest>.build_args.variant`
  * Moved the `files` key to `<manifest>.build_args.files`

## 0.3.0

* Enhancements
  * Files can be a string filename or an object with in / out
    A string is intrepreted as `{"in": "<string>"}`

## 0.2.0

* Enhancements
  * Added ability to take manifest over sdio
  * Changed "filename" to "in"
  * Changed "output" to "out"

## 0.1.1

* Enhanceents
  * Changed "input" to "filename"
