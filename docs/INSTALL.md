# LogLens installation guide

This is the installation guide for LogLens, intended for undergraduate computing students, new technical interns, or those with a similar level of technical experience. As LogLens only requires the Python standard library, it should successfully install and run on every machine; however, specific usage details may vary by machine.

## LogLens requirements

LogLens is a simple program; it does not require any additional installs, pip, or a continuous internet connection. All requirements are listed below:
- Python 3.10 or newer. Many machines already have Python installed; verify yours does first by typing `python`, `python3`, or `py` in the terminal. If Python is installed, at least one of these commands will show a version number; only use ones with Python version 3.10 or higher. 
- A network connection to download LogLens. Once the `.zip` file is downloaded, no further network connection is needed as LogLens always runs offline.
- Your CSV file(s) with columns named exactly `timestamp`, `level`, and `message`, all in lowercase.

## Downloading LogLens

To download LogLens, first [navigate to the main page of this repository on GitHub](/). Then, look for the green “code” button at the top of this main page and select the “Download ZIP” to download a `.zip` file of this repository. This file will most likely appear in the downloads folder; locate the file, then extract it. 

Once you have extracted the zip file, you can move the resulting folder to any place you like – but remember this location, as you will need it later. Before moving onto the next step, verify that the repository (folder) contains a file named `loglens.py`, and that you know the location of this folder in your terminal. Locating folders in your terminal depends on the machine, though generally there is a way to “copy absolute path” in your machine’s file manager. This path can be pasted into the terminal, and using `cd`, it should take you to the top level of the LogLens repository.

## Sample log test

To ensure your installation of LogLens is correct and that you have navigated to the correct folder, we recommend running the check below. This repository contains a sample log file, relative to the repository root, it is located at [./data/sample_logs.csv](../data/sample_logs.csv). We will use this sample file to run the check. Type the following command in your terminal, ensuring that your terminal is currently at the LogLens repository root:

```bash
PYTHON loglens.py —-file data/sample_logs.csv
```

where `PYTHON` is the command used to run Python. Depending on the machine, this command may be `python3`, `python`, or `py`. If this command outputs some kind of error, it is usually because your terminal is at the wrong location — see [Common issues and support](#common-issues-and-support) below. This is what you will see if the script ran correctly:

```text
Records matching ALL: 6
```

LogLens was not supplied a `--level` parameter, so it printed the total number of logs in the file. If you ran the test and received the above output, you are encouraged to move onto the next step.

## Run LogLens on your files

Before running LogLens on your own CSV (log) file, check that:
- The log file contains the columns `timestamp`, `level`, and `message`, all in lowercase.
- You either know the path from LogLens to your log file, or you have copied your log file and pasted it in the LogLens repository root.
- Your terminal is currently at the LogLens repository root.

If all points above have been successfully checked, you are well on your way to running your own files without issues. To run LogLens, counting logs on your own files with level `ERROR` (as an example), type

```bash
PYTHON loglens.py —file PATH/FILE.csv —-level ERROR
```

where `PYTHON` is the command used to run Python, `PATH` is the file path to your log file, and `FILE` is the filename of your log file (excluding the .csv in the name). If you copied the log file to the LogLens repository root, you can remove the `PATH/` in the command. In this example, `—-file PATH/FILE.csv` specifies the file being run, and `—-level ERROR` tells LogLens to only count logs with the log level of `ERROR`. `ERROR` can be replaced with either `INFO` or `WARN` to respectively count those log levels instead, and `—-level ERROR` can be removed entirely to count all logs!  However, `—-file`, `PATH`, and `FILE.csv` are all required arguments (unless the log file is in the LogLens repository root, then `PATH` should be excluded as well).

As a final reference, here is how I would run my own data, but do not run this on your own machine as it is just an example:

```bash
python loglens.py --file /Users/Alex/Desktop/system-log.csv --level ERROR
```

That is all you need to know to fully use LogLens. We hope you find this tool useful! If you encounter any bugs or issues, please refer to [Common issues and support](#common-issues-and-support) right below this text.

## Common issues and support

If you encounter a `FileNotFoundError`, then you are likely searching for LogLens or the CSV (log) file in the wrong location. Double check that your terminal is at the repository root (the first folder you obtained from the zip file), and that you can locate your CSV file from the repository root. Alternatively, you can copy your CSV file and paste it in the same directory as `loglens.py`, which is the LogLens repository root.
 
LogLens may also raise errors regarding column headers and arguments. Ensure that your CSV file only contains headers named `timestamp`, `level`, and `message` in lowercase, and in order. Additionally, LogLens must be run with the `—-file` argument, or the program will return an error. If using the `-—level` argument ensure you add one of `INFO`, `WARN`, and `ERROR` in uppercase. A basic command would look like this (but when running this command, make sure you are in LogLens’s repository root!):

```bash
PYTHON loglens.py —-file PATH/FILE.csv
```

where `PYTHON` is the command used to run Python, `PATH` is the file path to your log file, and `FILE` is the filename of your log file (excluding the .csv in the name).
 
If none of the solutions above have worked, you are encouraged to open a Public GitHub issue to ask for support. To protect your privacy, please do not attach your original CSV data. Instead, keeping the headers while replacing the contents of the file with a small amount of test data is encouraged. Additionally, when posting an issue, please provide a description of the problem, or we may not know how we can help you.
