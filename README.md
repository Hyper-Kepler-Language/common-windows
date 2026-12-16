# windows

The Windows API for hkl: the process and the system, the environment, message boxes,
a simple window, and errors with the system's own words. It binds `windows.h` of the
Windows SDK 10.0.26100, with `WIN32_LEAN_AND_MEAN`.

```
import std::io;
import std::string;
import windows;

int main() {
    println(ref format "process {process_id()}, up {tick_count() / 1000} s");
    switch by user_name() {
        ok name => { println(ref format "user: {name}"); }
        error failed => { println(ref format "{failed.code}: {failed.message}"); }
    }
    switch by environment_variable("PATH") {
        ok some path => { println(ref path); }
        ok none => { println("no PATH"); }
        error failed => { println(ref failed.message); }
    }
    return 0;
}
```

`examples/system` is a complete program: `hklc run examples/system/main.hkl` prints
what it finds and opens a window for a second and a half; with any argument it also
shows a message box.

## What it has

- `process_id()`, `tick_count()`, `sleep(milliseconds)`.
- `computer_name()`, `user_name()`, `environment_variable(name)`, as hkl texts. Texts
  go to Windows as UTF-16 and come back from it the same way, through the "W"
  functions.
- `message_box(caption, text, icon)` and `ask_yes_no(caption, text)`.
- `Window`: a window of its own class. `process_messages()` handles what is waiting
  and says whether the window is still open, `wait_until_closed()` handles messages
  until the user closes it, `set_title`. It is destroyed when the `Window` dies.
- A failure is a `WindowsError`: the code of `GetLastError` and what `FormatMessage`
  says about it. `error_of(code)` and `last_error()` make one.

What Windows has beyond this is in `windows::raw`, every declaration of `windows.h`,
called in `unsafe`.

## Using it

In `hkl.toml`:

```
[dependencies]
windows = { git = "https://github.com/Hyper-Kepler-Language/common-windows", version = "0.1" }
```

or, from a clone, `windows = "../common-windows"`.

It needs nothing beyond Windows itself: the program is linked with `kernel32`,
`user32` and `advapi32`, which every Windows has.

## Systems

Windows on x64: `raw.windows-x64.hkl`. `import raw;` takes the one of the system the
program is built for.

## Making the raw layer again

`raw.windows-x64.hkl` is made by `hklc bind` from `windows.h` of the Windows SDK, in
the repository's directory; the command is in its head:

```
hklc bind "C:/Program Files (x86)/Windows Kits/10/Include/10.0.26100.0/um/windows.h" -o . -D WIN32_LEAN_AND_MEAN --include-all --target x86_64-pc-windows-msvc --check
```

`--include-all` binds every header that `windows.h` reads, since they are all headers
of the system. `--check` builds a program of C and one of hkl and compares the layout
of every struct. `lib.hkl` is written by hand; the command never changes it.

## License

MIT, see `LICENSE`.
