# LogLens Installation Guide

This guide explains how to set up and use LogLens for the first time.

## Requirements

- Python 3.10 or newer
- A terminal
- A CSV log file (a sample file is included in the repository)
To check your Python version, run:
```bash
python --version
```
On some computers such as mac, you may need to use `python3` or `py` instead of `python`.
LogLens uses only the Python standard library, so no additional packages are required. It processes log files locally without uploading them.

## Setting Up LogLens
1. Open the GitHub repository.
2. Click Code → Download ZIP
3. Extract the downloaded ZIP file.
4. Open a terminal.
5. Use the `cd` command to go to the extracted folder.

Make sure you are in the repository root, which is the folder containing `loglens.py`.

The folder should contain the following files and directories:
```text
loglens.py
README.md
docs/
data/
```
No additional installation is required.

## Running LogLens with the Sample File
Before using your own CSV file, test the program with the included sample file.
Run the following command from the repository root:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
Expected output:
```text
Records matching ERROR: 2
```
To count all records, run:
```bash
python loglens.py --file data/sample_logs.csv
```
Expected output:
```text
Records matching ALL: 6
```

## Preparing Your Own CSV File
Make sure your CSV file contains the following column headers:
- `timestamp`
- `level`
- `message`
Make sure the column names are correct. The supported log levels are `INFO`, `WARN`, and `ERROR`.
See the [sample CSV file](../data/sample_logs.csv) for an example.

## Running LogLens with Your Own File
Use `--file` to enter the path to your CSV file. The `--level` argument is optional. If you do not include it, LogLens counts all records.
For example, if your file is named `mylog.csv` and is in the repository root, run:
```bash
python loglens.py --file mylog.csv --level ERROR
```
To see the available command-line options, run:
```bash
python loglens.py --help
```

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Python command does not work | Check that Python 3.10 or newer is installed. |
| File not found | Check the file path and make sure you are in the repository root. |
| CSV format error | Check the required column headers. |
| Invalid log level | Use `INFO`, `WARN`, or `ERROR` in uppercase. |

## Reporting Issues

If you still have problems, open a GitHub issue and describe the problem.
If needed, include a small CSV example without any sensitive information. Do not share private or sensitive log files.

For more information, see the [README](../README.md).
