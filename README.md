# LogEye

[![CI](https://github.com/MattFor/logeye/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/logeye/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/logeye)](https://pypi.org/project/logeye/)
[![Python](https://img.shields.io/pypi/pyversions/logeye)](https://pypi.org/project/logeye/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Understand exactly what your code is doing in real time, no debugger needed.**

![Four Python scripts with @log and what LogEye prints when they run: an average with each change of total, a recursive factorial and a shortest path in plain sentences, and changes to an object and a dict](https://raw.githubusercontent.com/MattFor/logeye/master/docs/images/showcase.png)

## Features

LogEye is a runtime logger for Python. It shows variable changes, function calls and changes to data as they occur.

It works like `print()` debugging, but it is automatic and structured. Add one `@log` line to start, and remove it to
stop.

### Who is it for?

LogEye shows each step that your code takes. It is for:

- beginners who learn to program
- students who study algorithms
- teachers who explain concepts

You do not need `print()` calls or a debugger. Run your code and read the log.

Instead of this:

```python
print(x)
print(y)
print(queue)
```

add one `@log` and get this:

```commandline
Popped (0, 'A') from queue
Pushed (1, 'B') onto queue
Pushed (4, 'C') onto queue
```

### What does it do?

Core features:

- tells each step of an algorithm in plain sentences (educational mode)
- logs values and finds their variable names automatically
- traces function calls, local variables and return values
- tracks changes to objects and data structures as they occur
- formats messages with `{}` placeholders and `$name` templates

Advanced features:

- filters variables and sets the detail level (`level`, `filter`, `threshold`)
- writes logs to files or to stdout
- tracks nested structures recursively
- finds names in the source code (AST), multi-line assignments included

Name inference is best-effort. In some unusual code, it can give the wrong name.

#### What exactly does it track?

You do not change the code that you log. LogEye shows:

- function calls and return values
- local variables in functions
- changes to object attributes
- list, dict, set and deque changes, `heapq` operations included
- nested structures
- recursion and call depth
- generators, exceptions, builtins, async functions and async generators

#### It never changes what your program does

LogEye only watches:

- a list that your function sorts in place is also sorted for the caller
- an object keeps its class and its methods
- two names for one list continue to refer to the same list

In this example, the caller gets the sorted list:

```python
from logeye import log


@log
def sort_scores(scores):
	scores.sort(reverse=True)


results = [72, 95, 58]
sort_scores(results)
print(results)
```

```commandline
[0.003s] example.py:10 (call) sort_scores args=([72, 95, 58])
[0.004s] example.py:4 (set) sort_scores.scores = [72, 95, 58]
[0.004s] example.py:6 (change) sort_scores.scores.sort(...) -> [95, 72, 58]
[0.004s] example.py:6 (return) sort_scores args=([72, 95, 58]) -> None
[95, 72, 58]
```

## Install

```bash
pip install logeye
```

LogEye has no dependencies. It runs on Python 3.8 to 3.14, on all operating systems.

## Usage

### Quick example

```python
from logeye import log


@log
def add(a, b):
	return a + b


add(2, 3)


@log(mode="edu")
def add_edu(a, b):
	return a + b


add_edu(2, 3)
```

Output:

```commandline
[0.004s] example.py:9 (call) add args=(2, 3)
[0.004s] example.py:4 (set) add.a = 2
[0.004s] example.py:4 (set) add.b = 3
[0.004s] example.py:6 (return) add args=(2, 3) -> 5
[0.004s] Calling add_edu(2, 3)
[0.004s] Defined add_edu.a = 2
[0.004s] Defined add_edu.b = 3
[0.004s] add_edu(2, 3) returned 5
```

### Table of contents

- [Who is it for?](#who-is-it-for)
- [What does it do?](#what-does-it-do)
  - [What exactly does it track?](#what-exactly-does-it-track)
  - [It never changes what your program does](#it-never-changes-what-your-program-does)
- [Quick start](#quick-start)
- [Educational mode](#educational-mode)
  - [Before and after](#before-and-after)
  - [What changes in educational mode](#what-changes-in-educational-mode)
  - [Example: educational factorial](#example-educational-factorial)
- [Logging functions](#logging-functions)
- [Advanced function logging](#advanced-function-logging)
- [Logging objects](#logging-objects)
- [Messages](#messages)
- [Utility functions](#utility-functions)
- [Output format](#output-format)
- [Demos](#demos)
- [Limitations](#limitations)
- [Contributing](#contributing)
  - [Contact](#contact)
  - [Notable contributors](#notable-contributors)
- [License](#license)
  - [Inspiration](#inspiration)

### Quick start

```python
from logeye import log

x = log(10)
message = log("Hello from {name}", name="Matt")


@log(level="call")
def add(a, b):
	something = 2 + 2  # Unused
	return a + b


add(2, 2)

name = "Matt"
message2 = log("Hello from $name")

config = log({"debug": True, "port": 8080})
config.port = 9090
config["debug"] = False
```

Example output:

```commandline
[0.003s] example.py:3 (set) x = 10
[0.004s] example.py:4 (set) message = 'Hello from Matt'
[0.004s] example.py:13 (call) add args=(2, 2)
[0.004s] example.py:10 (return) add args=(2, 2) -> 4
[0.005s] example.py:16 (set) message2 = 'Hello from Matt'
[0.005s] example.py:18 (set) config = {'debug': True, 'port': 8080}
[0.005s] example.py:19 (change) config.port = 9090
[0.005s] example.py:20 (change) config.debug = False
```

### Educational mode

Educational mode tells each step of an algorithm in a plain sentence. It shows:

- function calls without internal detail
- variable changes as "Defined" and "Set" lines
- data structure operations in plain words
- less noise

Turn it on for all code or for one function:

```python
from logeye import log, set_mode

# Globally
set_mode("edu")


# Locally
@log(mode="edu")
def my_function(): ...
```

#### Before and after

Both blocks show the same Dijkstra run with a `heapq` priority queue, from [demos/06_graphs.py](demos/06_graphs.py).

##### Default mode

With `filter=["distances", "queue"]`, which shows only these two variables:

```text
(set) dijkstra.distances = {'A': inf, 'B': inf, 'C': inf, 'D': inf}
(change) dijkstra.distances.A = 0
(set) dijkstra.queue = [(0, 'A')]
(change) heappop(dijkstra.queue) -> (0, 'A') | []
(change) dijkstra.distances.B = 1
(change) heappush(dijkstra.queue, (1, 'B')) -> [(1, 'B')]
(change) dijkstra.distances.C = 4
(change) heappush(dijkstra.queue, (4, 'C')) -> [(1, 'B'), (4, 'C')]
(change) heappop(dijkstra.queue) -> (1, 'B') | [(4, 'C')]
(change) dijkstra.distances.C = 3
(change) heappush(dijkstra.queue, (3, 'C')) -> [(3, 'C'), (4, 'C')]
...
```

---

##### Educational mode

```text
Calling dijkstra({'A': {'B': 1, 'C': 4}, 'B': {'C': 2, 'D': 5}, 'C': {'D': 1}, 'D': {}}, 'A')
Defined dijkstra.graph = {'A': {'B': 1, 'C': 4}, 'B': {'C': 2, 'D': 5}, 'C': {'D': 1}, 'D': {}}
Defined dijkstra.start = 'A'
Defined dijkstra.distances = {'A': inf, 'B': inf, 'C': inf, 'D': inf}
Set dijkstra.distances.A = 0
Defined dijkstra.visited = set()
Defined dijkstra.queue = [(0, 'A')]
Popped (0, 'A') from queue
Defined dijkstra.distance = 0
Defined dijkstra.node = 'A'
Added A to visited
...
Set dijkstra.distances.B = 1
Pushed (1, 'B') onto queue
...
dijkstra({'A': {'B': 1, 'C': 4}, 'B': {'C': 2, 'D': 5}, 'C': {'D': 1}, 'D': {}}, 'A') returned {'A': 0, 'B': 1, 'C': 3, 'D': 4}
```

#### What changes in educational mode

- Function calls read like code:

  ```text
  Calling foo(1, b=2)
  ```

- Raw `args` and `kwargs` dictionaries do not show.

- LogEye removes internal noise:

  - no `<func ...>`
  - no test or module prefixes
  - no file names or line numbers

- Data structure operations use plain words:

  ```text
  Added 5 to the end of arr
  ```

#### Example: educational factorial

```python
from logeye import log, l

l("FACTORIAL")


@log(mode="edu")
def factorial(n):
	if n == 1:
		return 1
	return n * factorial(n - 1)


factorial(5)
```

Output:

```text
[0.003s] example.py:3 FACTORIAL
[0.004s] Calling factorial(5)
[0.004s] Defined factorial.n = 5
[0.004s] Calling factorial#2(4)
[0.004s] Defined factorial#2.n = 4
[0.004s] Calling factorial#3(3)
[0.004s] Defined factorial#3.n = 3
[0.004s] Calling factorial#4(2)
[0.004s] Defined factorial#4.n = 2
[0.004s] Calling factorial#5(1)
[0.004s] Defined factorial#5.n = 1
[0.004s] factorial#5(1) returned 1
[0.004s] factorial#4(2) returned 2
[0.004s] factorial#3(3) returned 6
[0.004s] factorial#2(4) returned 24
[0.004s] factorial(5) returned 120
```

Use educational mode to:

- learn recursion
- understand sorting algorithms
- teach data structures
- check logic quickly without a debugger

[demos/05_educational_mode.py](demos/05_educational_mode.py) shows bubble sort, binary search and radix sort in
educational mode.

### Logging functions

Decorate a function or wrap it with `log`:

```python
from logeye import log


@log
def add(a, b):
	total = a + b
	return total


add(2, 3)
```

```commandline
[0.004s] example.py:10 (call) add args=(2, 3)
[0.004s] example.py:4 (set) add.a = 2
[0.004s] example.py:4 (set) add.b = 3
[0.004s] example.py:6 (set) add.total = 5
[0.004s] example.py:7 (return) add args=(2, 3) -> 5
```

LogEye logs:

- the function call
- changes to local variables in the function
- the return value

LogEye also traces recursion, nested functions, generators, exceptions, methods, builtins (`log(len)`), async functions
and async generators. See [demos/02_functions.py](demos/02_functions.py) and
[demos/10_native_and_async.py](demos/10_native_and_async.py).

### Advanced function logging

Give options to `@log(...)` to change how LogEye logs a function.

#### Detail level

```python
from logeye import log


@log(level="call")
def foo():
	x = 10
	return x
```

##### Levels

- `"call"`: only function calls and return values
- `"state"`: variable changes and the result, no call lines
- `"full"`: everything (default)

#### Filters and thresholds

```python
from logeye import log


@log(filter=["x"])
def foo():
	x = 10
	y = 20
	return x + y
```

LogEye logs only the variables in `filter`.

```python
from logeye import log


@log(threshold={"velocity": ("relative", 0.1), "hp": ("absolute", 5)})
def tick():
	velocity = 10.0
	hp = 100
	...
```

LogEye skips small numeric changes until they add up to the threshold. A threshold is one of these:

- a number (absolute)
- an `("absolute" | "relative", value)` tuple
- a mapping from a variable name to one of the two above

#### Log file

```python
from logeye import log


@log(filepath="logs/my_func.log")
def foo():
	x = 10
	return x
```

LogEye writes the logs of this function to the file, not to stdout.

#### Combined options

```python
from logeye import log


@log(level="state", filter=["queue"], filepath="queue.log")
def process():
	queue = []
	queue.append(1)
	queue.append(2)
```

[demos/08_filtering.py](demos/08_filtering.py) shows each option on the same function.

### Logging objects

`log()` wraps a mapping in a logged object. You can also use attribute access on it:

```python
from logeye import log

settings = log({"theme": "dark", "volume": 3})
settings.theme = "light"
settings.volume += 1
```

Decorate a class with `@log` to log the construction of each instance and each change to it:

```python
from logeye import log


@log
class User:
	def __init__(self):
		self.name = "Matt"
		self.active = True


user = User()
user.name = "For"
```

```commandline
[0.003s] example.py:3 (set) settings = {'theme': 'dark', 'volume': 3}
[0.003s] example.py:4 (change) settings.theme = 'light'
[0.003s] example.py:5 (change) settings.volume = 4
[0.003s] example.py:15 (call) user <- User.__init__
[0.003s] example.py:11 (set) user.name = 'Matt'
[0.003s] example.py:12 (set) user.active = True
[0.003s] example.py:16 (change) user.name = 'For'
```

Instances stay real instances: `type(user) is User` is still true. See [demos/04_classes.py](demos/04_classes.py).

### Messages

Give `log()` a string to log a formatted message:

```python
from logeye import log

name = "Matt"
email = "mattfor@relaxy.xyz"
log("Current user: $name, email: $email")

# Also works like this!
log("Current user: {}, email: {}", "Matt", "mattfor@relaxy.xyz")
```

```commandline
[0.003s] example.py:5 Current user: Matt, email: mattfor@relaxy.xyz
[0.004s] example.py:8 Current user: Matt, email: mattfor@relaxy.xyz
```

`$name` placeholders take values from the caller's scope. `{}` placeholders take the arguments. `$fpath`, `$rpath` and
`$apath` give the name, the relative path and the absolute path of the current file.

LogEye expands only the template. An argument that contains `$something` or `{}` prints without changes.

The template is the first argument, also when it is an f-string or a variable. Do not put text from users in it. A
`$name` in that text prints the value of your variable `name`. If the call has more arguments, `{name}` and
`{name.attribute}` do the same. Give such text as an argument: `log("{}", text)`.

### Utility functions

#### `watch(value, name=None)`

Logs a value and does not wrap or change it. Then it reports each change to the variable that holds the value.

#### `toggle_logs(True/False)`

Turns all logging on or off.

#### `set_path_mode(mode)`

Sets how the output shows file paths. Values:

- `absolute`: the full path
- `project`: the path relative to the working folder
- `file`: the file name only (default)

#### `set_output_formatter(func)`

Replaces the default formatter.

Signature:

```python
func(elapsed, kind, name, value, filename, lineno)
```

The formatter can take fewer positional arguments, for example `func(elapsed, kind, name, value)`. If it returns
`None`, LogEye drops the line.

#### `reset_output_formatter()`

Restores the built-in formatter.

#### `stop_watching()`

Removes the line tracer that `watch()` installs and restores the tracer that was there before.

### Output format

By default, a line looks like this. The path is the file name only: change it with `set_path_mode`.

```commandline
[0.123s] file.py:42 (set) x = 10
```

A plain message:

```commandline
[0.123s] file.py:42 some text
```

#### File logging

```python
from logeye import set_global_log_file, toggle_global_log_file

set_global_log_file("logs/app.log")
toggle_global_log_file(True)
```

LogEye now writes all logs to this file. To stop, call `toggle_global_log_file(False)`.

### Demos

[demos/](demos/) is a guided tour with one topic in each file. It starts with a one-minute quick start. Then it shows
educational mode, classes, filtering, file output and async functions. Run one demo, or all of them:

```bash
python demos/01_quickstart.py
python demos/run_all.py
```

CI compares the output of each demo with the files in [tests/demo_output/](tests/demo_output/). Read those files to see
what a demo prints without running it.

### Limitations

- Name inference is **best-effort**. It can fail in complex or very dynamic expressions.
- In some edge cases, LogEye uses a generic name or a plain message. Examples are deeply nested calls, chained
  expressions and unusual syntax.
- LogEye does **not trace lambda functions** unless you wrap them with `log()`.
- Function tracing uses `sys.settrace()`. This adds overhead, which can matter in code where speed is important.
- Debuggers and coverage tools also use `sys.settrace()`. While a `@log` function runs, you cannot step through it with
  pdb or measure its coverage.
- LogEye traces a coroutine that a logged coroutine awaits only when you log it too.
- Some container changes have no call on their line to explain them. Examples are `arr[i] = x` on a list that your
  function received, or a change in another function. LogEye reports such a change as the new value of the container.
  It always names calls like `arr.sort()` or `heapq.heappush(arr, x)`.
- `log(container)` returns a logging copy. Use the returned value, not the original.
- In deeply recursive or multithreaded code, the log can be noisy and hard to follow.
- AST analysis needs the source files. It can fail where there is no source code, for example in compiled or
  obfuscated code and in some REPLs.
- Tuple assignment tracking depends on call order. It can give unexpected results in complex expressions.
- The output is for debugging and introspection. It is not for structured logging or production telemetry.

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) gives the setup, the CI checks
and the release steps.

### Contact

For questions, ideas or problems:

- open an [issue](https://github.com/MattFor/logeye/issues)
- send an email to [mattfor@relaxy.xyz](mailto:mattfor@relaxy.xyz)
- add `mattfor` on Discord

### Notable contributors

- [@OutSquareCapital](https://github.com/OutSquareCapital) helped with typing and refactoring.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

### Inspiration

The idea came at Warsaw IT Days 2026, during the Python lecture "Logging module adventures". I thought there had to be
an easier way to log without repeating myself all the time, and there was.
