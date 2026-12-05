# doneberry
![test](https://github.com/yishannn08/robosys2026/actions/workflows/test.yml/badge.svg)

`doneberry` is a command-line bidirectional translator between **Malay** and **Japanese**. It reads text line by line from standard input, detects the source language automatically, and prints the translated result to standard output.

## Purpose & Use Cases

- **Bidirectional Translation**: Converts Malay text into Japanese and Japanese text into Malay by default, with an optional `-t` flag to specify any target language.
- **Pipe Support**: Works with standard Unix pipes (|) to translate single lines, multi-line text, or files.
- **Zero External Dependencies**: Implemented using only Python built-in standard libraries (`sys`, `json`, `urllib`), so no `pip install` or virtual environment setup is required.

## Installation

```bash
$ git clone https://github.com/yishannn08/robosys2026.git
$ cd robosys2026
$ chmod +x doneberry
```

## Usage

Pass input text to `./doneberry` via standard input. Each non-empty line is translated and printed directly to standard output.

### 1. Malay to Japanese
```bash
$ echo "anjing" | ./doneberry
犬
```

### 2. Japanese to Malay

```bash
$ echo "ありがとうございます" | ./doneberry
Terima kasih
```

### 3. Specify Target Language 
Auto-detect the source language and translate into a specified target language (e.g., `en`, `ja`, `ms`):
```bash
$ echo "ありがとうございます" | ./doneberry -t en
Thank you
```

## Input Specifications & Error Handling

doneberry checks the input and exits with status 1 when:

- **Empty input**: Prints `No input` and exits with `1`.
- **Non-alphabetic / numeric-only lines** (e.g., `echo "12345" | ./doneberry`): Prints `Invalid input` and exits with `1`.
- **Invalid command-line arguments** (e.g., `./doneberry arg1` or `./doneberry -t`): Prints `Usage: doneberry [-t lang] < text` and exits with `1`.
- **Network failure**: Prints `Translation error` and exits with `1`.

### Tested Environments
- **OS**: Ubuntu 24.04 (`ubuntu-latest`)
- **Python**: 3.10, 3.11, 3.12, 3.13, 3.14

## License

- This software package is licensed under the [BSD 3-Clause License](LICENSE).
- © 2026 CHAI YI SHAN

