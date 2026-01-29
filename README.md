# EasySepa

EasySepa is a desktop application for generating SEPA (Single Euro Payments Area) XML files from CSV data. It helps you map CSV columns to SEPA fields, validates the resulting data, and produces standards-compliant PAIN messages for credit transfers and direct debits.

## Features

- Generate SEPA XML from CSV data with a guided UI.
- Supports multiple PAIN formats:
  - `pain.001.001.03` and `pain.001.001.09` (credit transfer)
  - `pain.008.001.08` and `pain.008.001.11` (direct debit)
- Built-in validation against the corresponding XSD schema.
- CSV header mapping and reusable field mapping configurations.

## Requirements

- Java 21 (JDK)

> Releases include start scripts, so no local Maven installation is required when running a packaged release.

## Quick start

### Run a release build

1. Download the latest release.
2. Use the included start script (no local Maven required):
   - macOS/Linux: `./easysepa.sh` (or the script name provided in the release)
   - Windows: `easysepa.bat`

### Run from source

```bash
./mvnw javafx:run
```

On Windows:

```bash
mvnw.cmd javafx:run
```

## How to use

1. **Select a SEPA format** in the application (credit transfer or direct debit version).
2. **Choose a CSV file** and the correct separators (field and decimal separators).
3. **Map CSV columns to SEPA fields** or define fixed values for required fields.
4. **Preview transactions** to verify correctness.
5. **Generate the SEPA XML file**, which is validated against the corresponding XSD.

## Project documentation

- Template and format extension guide: [`docs/TEMPLATE_GUIDE.md`](docs/TEMPLATE_GUIDE.md)
