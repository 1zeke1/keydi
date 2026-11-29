<p align="center">
  <img src="keydi.png" alt="KeyDi" width="64" height="64">
</p>

<h1 align="center">KeyDi</h1>

A minimal, standalone Windows utility written in **Rust** that disables your keyboard system-wide with a single click—while keeping your mouse active so you can re-enable it anytime.

Perfect for cleaning your keyboard, keeping cats or kids from typing random commands, or preventing accidental keypresses while watching movies.

---

## Features

- **One-Click Toggle:** Simple, fixed-size (`300×160`) interface with **Disable** and **Enable** buttons and a live status indicator.
- **System-Wide Blocking:** Uses the native Windows low-level keyboard hook (`WH_KEYBOARD_LL`) to intercept key presses (`WM_KEYDOWN`, `WM_KEYUP`, `WM_SYSKEYDOWN`, `WM_SYSKEYUP`) across all standard applications.
- **Mouse Stays Active:** Only keyboard input is blocked, so you can always click **Enable** or close the app.
- **Built-In Safety Net:** Automatically re-enables the keyboard when the application closes—or even if an unexpected panic occurs.
- **Low Resource Usage:** Runs the hook on a dedicated background thread and avoids continuous 60 FPS UI redraws, idling at ~0% CPU.
- **Single Portable Executable:** No installer and no external runtime dependencies—compiled with `opt-level = "z"`, LTO, and stripped symbols.

---

## Download & Usage

1. Download the latest `keydi.exe` from the [Releases](https://github.com/1zeke1/keydi/releases) page.
2. Run `keydi.exe`.
3. Click **Disable** to lock your keyboard.
4. Click **Enable** (or simply close the window) to restore keyboard input.

> **Note:** Because the binary is unsigned, Windows SmartScreen may show a warning on first launch. Click **More info → Run anyway**, or build it yourself from source below.

---

## Build It Yourself

KeyDi is **Windows-only** (it relies directly on the Win32 API and will refuse to compile on Linux/macOS).

### Prerequisites

- **Windows 10 / 11**
- **Rust toolchain** (install via [rustup.rs](https://rustup.rs/))
- **Microsoft C++ Build Tools** (required by the `x86_64-pc-windows-msvc` target — select *"Desktop development with C++"* in the Visual Studio Installer)

### Build Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/1zeke1/keydi.git
   cd keydi
   ```

2. Build the optimized release binary:
   ```bash
   cargo build --release
   ```

3. Find the compiled executable at:
   ```text
   target\release\keydi.exe
   ```

To run in debug mode directly:
```bash
cargo run
```

---

## How It Works

1. On startup, KeyDi spawns a dedicated `keydi-hook` thread that registers a Win32 low-level keyboard hook via `SetWindowsHookExW(WH_KEYBOARD_LL, ...)` and runs a Win32 message loop (`GetMessageW`).
2. Clicking **Disable** / **Enable** flips a global `AtomicBool` (`BLOCKING`).
3. While `BLOCKING` is `true`, the hook callback returns `LRESULT(1)` for keyboard events, consuming them before they reach other applications.
4. On exit (`on_exit`) or panic (`std::panic::set_hook`), `BLOCKING` is reset to `false` and the hook is cleanly unhooked (`UnhookWindowsHookEx`).

---

## Notes & Limitations

- **Elevated (Administrator) windows:** Due to Windows UIPI (User Interface Privilege Isolation), a non-elevated hook cannot block input sent to applications running as Administrator. If you need to block input in elevated apps as well, run `keydi.exe` as Administrator.
- **`Ctrl + Alt + Del`:** Handled directly by the Windows kernel (Secure Attention Sequence) and cannot be blocked by user-mode hooks, so it always works as an emergency escape hatch.

---

## Tech Stack

- [Rust](https://www.rust-lang.org/) (Edition 2021)
- [windows-rs](https://github.com/microsoft/windows-rs) — Win32 API bindings
- [eframe / egui](https://github.com/emilk/egui) — Lightweight immediate-mode GUI

---

## License

This project is open source. *(Add your preferred license file, e.g. MIT, to the repository.)*
