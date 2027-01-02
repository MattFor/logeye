<h1><img src="https://raw.githubusercontent.com/MattFor/logeye/master/docs/images/logo.webp" alt="LogEye" height="72"></h1>

[![CI](https://github.com/MattFor/logeye/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/logeye/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/logeye)](https://pypi.org/project/logeye/)
[![Python](https://img.shields.io/pypi/pyversions/logeye)](https://pypi.org/project/logeye/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/T2yNra8A9x)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)

**Shows what Python code does in real time, with no debugger.**

![A shopping cart script runs line by line beside its LogEye trace, and the second call starts with the tea of the first call in its cart](https://raw.githubusercontent.com/MattFor/logeye/master/docs/images/showcase.gif)

One `@log` line, and the bug is in plain sight: the second cart starts with the tea of the first one, because Python shares
a default list between calls.

**[logeye.mattfor.com](https://logeye.mattfor.com)** runs Python with LogEye in the browser, with sample algorithms and a form for the options.

## Features

- Each call, return value and variable change prints as it occurs, with its file and line. Nothing to step through.
- Lists, dicts, sets, deques, `heapq` calls and object attributes report each change by name, also when they are nested.
- Educational mode tells an algorithm in plain sentences, for students and teachers.
- Filters, detail levels and thresholds keep a long run short. The log can also go to a file.
- The program keeps its behaviour: objects keep their class, and a list sorted in place is sorted for the caller too.
- To stop, remove the `@log` line and the import.

## Install

```bash
pip install logeye
```

LogEye has no dependencies. It runs on Python 3.8 to 3.14, on all operating systems.

## Usage

```python
from logeye import log

total = log(10)  # (set) total = 10
config = log({"port": 8080})  # logs each later change of config
log("Listening on $total sockets")  # a message with values from the scope


@log  # every step of a function
def area(w, h): ...


@log(level="call", filepath="a.log")  # only calls and results, in a file
def load(path): ...


@log  # each new object and each change to it
class User: ...
```

### Educational mode

![A bracket checker runs with educational mode on, and each step prints as a sentence, such as "Added ( to the end of stack" and "Popped ( from stack"](https://raw.githubusercontent.com/MattFor/logeye/master/docs/images/educational-mode.gif)

`@log(mode="edu")` does it for one function, `set_mode("edu")` for all code.

The [guide](docs/guide.md) explains every option, the output format and the limitations. [demos/](demos/) is a tour with one
topic in each script: `python demos/01_quickstart.py`.

## Contributing

Bug reports, ideas and pull requests are welcome in the [issues](https://github.com/MattFor/logeye/issues).
[CONTRIBUTING.md](CONTRIBUTING.md) gives the setup, the CI checks and the release steps.

### Notable contributors

- [@OutSquareCapital](https://github.com/OutSquareCapital) helped with typing and refactoring.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

### Inspiration

The idea came at Warsaw IT Days 2026, during the Python lecture "Logging module adventures". I thought there had to be
an easier way to log without repeating myself all the time, and there was.
