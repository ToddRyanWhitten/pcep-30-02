# Python Essentials 1 | PCEP-30-02: Module 1

Study notes and examples for **Introduction to Python and Computer Programming**.
These are a starting point to expand while working through the course, not a
replacement for the official material.

## 1. Introduction to programming

- A **program** is a sequence of instructions that tells a computer what to do.
  A programmer writes those instructions as **source code**.
- An **algorithm** is a step-by-step method for solving a problem. For example:
  ask for two numbers, add them, and display the result.
- A computer's processor executes machine instructions. Programming languages
  let people express instructions in a more readable form.
- Natural languages are used for human communication; programming languages
  provide precise instructions for computers. An instruction list is the
  complete set of commands in a sequence.
- A language has an **alphabet** (allowed symbols), **lexis** (valid words or
  tokens), **syntax** (rules for combining them), and **semantics** (meaning).
  Valid syntax alone does not guarantee that a program does what you intended.
- A **compiler** translates code into another form before it is executed. An
  **interpreter** executes a program using an implementation of the language.
  Real implementations can combine both approaches: CPython compiles source to
  bytecode, which its virtual machine executes.

## 2. Introduction to Python

Python is a high-level, general-purpose programming language designed with
readability in mind. It is used for tasks such as automation, web development,
and data analysis. Guido van Rossum created Python and named it after Monty
Python's Flying Circus; its first public release was in 1991. Python is open
source and available on multiple operating systems.

The **language** is the specification; an **implementation** runs programs
written in it. CPython is the standard and most widely used implementation.
Other implementations include PyPy, Jython, and IronPython; their supported
Python versions and environments can differ.

## 3. Install and run Python

1. Install a current Python 3 release from [python.org/downloads](https://www.python.org/downloads/)
   or follow your operating system's instructions. On Windows, the installer
   can add Python to `PATH`.
2. Open a terminal (Command Prompt or PowerShell on Windows) and check the
   version:

   ```sh
   python3 --version
   ```

   On Windows, use `py -3 --version` if `python3` is not available. Some
   systems use `python --version` for Python 3 instead. Confirm the reported
   major version is 3.
3. From the repository root, run the example:

   ```sh
   python3 examples/hello.py
   ```

   On Windows, use `py -3 examples/hello.py` instead. Expected output:

   ```text
   Hello, Python!
   ```

The terminal starts programs; the Python **interactive prompt** evaluates
Python input. To try it, run `python3` (or `py -3` on Windows), enter
`print("Hello, Python!")` at the `>>>` prompt, then enter `exit()` to leave.
Do not type `>>>` itself. A script such as `examples/hello.py` stores code in a
file so it can be run again.

**IDLE** (Integrated Development and Learning Environment) is a Python
development environment. A **debugger** lets you run code step by step and
inspect its execution.

## Practice

1. Describe an everyday task as an algorithm with ordered steps.
2. Explain the difference between source code, an implementation, and a
   running program.
3. Change the message in the example, run it again, and observe the output.
4. Remove a closing parenthesis temporarily, run the script, and read the
   syntax error. Restore the parenthesis and confirm it runs again.

## References

- [Python Essentials 1 course](https://www.pythoninstitute.org/python-essentials-1)
- [Python documentation: Using Python](https://docs.python.org/3/using/)
- [Python tutorial](https://docs.python.org/3/tutorial/)
