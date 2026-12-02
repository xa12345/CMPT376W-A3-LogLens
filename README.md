# LogLens - Count your log levels fast

LogLens is a local command-line Python script that counts records in a CSV (log) file. It is primarily intended for use by undergraduate computing students and new technical interns. Basic CSV file and terminal knowledge is recommended to use LogLens, but is not required. It counts log levels in your data, so you can make more informed decisions for your system. However, it does not diagnose system failures or propose changes. Your data is secure, as LogLens always runs locally within your system, never transmits information online, and never modifies your CSV.

## Quick start

This is a quick start guide for experienced or highly technical users — for a detailed install guide with examples, see [INSTALL.md](./docs/INSTALL.md).

Python version 3.10 or higher is required to successfully run LogLens. LogLens does not have any other dependencies; any device that can run Python should be able to run LogLens. To run LogLens, first navigate to the top level of its repository. Then, run `loglens.py`:

```bash
PYTHON loglens.py —-file PATH/FILE.csv —level LEVEL
```

where `PYTHON` is your machine’s command used to run Python, `PATH` is the file path to your log file, `FILE` is the name of your log file, and `LEVEL` is one of `INFO`, `WARN`, and `ERROR` in uppercase, depending on the log level you wish to count. `—-file` is required but `—-level` is optional; when omitted it counts the total number of records. Your CSV file must also contain the columns `timestamp`, `level`, and `message` in lowercase. It is also sufficient to move `FILE.csv` to the same directory as `loglens.py`; if this is done, then `PATH` is not required.

## Questions

If you have any problems with the installation of LogLens, please follow the instructions at the bottom of [INSTALL.md](./docs/INSTALL.md). Outside of installation, if LogLens is not working as intended, please create a GitHub Issue describing the bug. Please describe the problem in detail and how to replicate the issue, so we can best address the problem. Additionally, if you have any further questions regarding LogLens, feel free to contact the maintainer below. 

## Contact

Email: (maintainer’s email here, add more contacts if required)
