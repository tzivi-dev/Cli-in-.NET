# File Bundler CLI

A command-line interface (CLI) tool for bundling multiple code files into a single text file.

## Prerequisites
- **.NET 8.0 SDK** (or .NET 7.0, depending on the target framework configured in `fib.csproj`).

## Setup & Usage
1. Build the project in Visual Studio or run `dotnet build` inside the `Server/open` directory.
2. Run the executable from the folder containing your code files:

```bash
fib bundle --language <languages> --output <output_file> [options]

```

### Options

* `-l, --language <languages>` **(Required)**: Programming languages to include, separated by commas (e.g., `js,py,java`).
* `-o, --output <output_file>` **(Required)**: Name or path of the output file.
* `-n, --note [y|n]`: Include source file notes in the output (default: `n`).
* `-s, --sort [y|n]`: Sort files before bundling (default: `n`).
* `-r, --removeEmptyLines [y|n]`: Remove empty lines from the output (default: `n`).
* `-a, --author <author_name>`: Add the author's name to the output file.

### Example

```bash
fib bundle --language java --output bundled.txt --note y --sort y --removeEmptyLines y --author "Your Name"
```
