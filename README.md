# typing_speed_test

A simple console typing speed test written in C.

## How it works

- The timer starts when you press your first key (except SHIFT and CAPSLOCK).
- Type your text, then press **Enter** to stop the timer.
- Your result is shown in **words per minute (WPM)**.

There is no spell checking — words are counted simply by the spaces you type.

## Requirements

- A C compiler (e.g. GCC)
- Windows (the program uses `conio.h` and `windows.h`)

## Build and run

```sh
gcc typing_speed_test.c -o typing_speed_test
./typing_speed_test
