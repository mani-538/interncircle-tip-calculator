# InternCircle — Project 02: Tip Calculator

A Flutter Tip Calculator built for the InternCircle App Development internship using `StatefulWidget`, safe numeric parsing, live state updates with `setState`, and Material 3 cards.

## Features

- Bill amount input (`TextField`) with safe `double.tryParse` handling (empty or invalid inputs fall back to `0` without crashing)
- Tip percentage slider (`0%` to `30%`, 30 divisions)
- People counter (`-` and `+` buttons) clamped so count never goes below `1`
- Live calculations via getters for Tip, Total, and Per-Person amounts formatted with `toStringAsFixed(2)`
- Card-based UI designed for narrow mobile viewports

## Test Cases Verified

| Bill Amount   | Tip % | People                 | Expected Tip | Expected Total | Per Person | Status          |
| ------------- | ----- | ---------------------- | ------------ | -------------- | ---------- | --------------- |
| `1000`        | `10%` | `4`                    | `100.00`     | `1100.00`      | `275.00`   | Pass            |
| Empty / `abc` | `10%` | `1`                    | `0.00`       | `0.00`         | `0.00`     | Pass (no crash) |
| `500`         | `15%` | `1` (after `-` clicks) | `75.00`      | `575.00`       | `575.00`   | Pass            |

## Screenshot

![Sample Calculation Screenshot](screenshot.png)

## DartPad Link

- Add your live DartPad URL here: `https://dartpad.dev/`

## Submission Notes

- Repository: `https://github.com/mani-538/interncircle-tip-calculator.git`
- Submitted via **My Tasks** on the InternCircle dashboard.
