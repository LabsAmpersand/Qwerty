<p align="center"><img src="docs/banner.jpg" width="100%" alt="Qwerty, your desk is full of buttons now. A hand in a red sleeve knocks on a low-poly desk next to keys that spell QWERTY, and rings spread out from it. Work in progress, for Windows."></p>

Tap your desk and your laptop does something. One corner can mute your call, another can take a screenshot, and a third can open your homework.

There's nothing to stick on the desk. Every spot sounds a little different when you tap it, so Qwerty listens through your laptop's microphone and works out where you tapped.

> [!NOTE]
> Qwerty is a work in progress, and it's Windows only (10 or 11). Expect it to miss a tap now and then.

## Get it

1. Download `Qwerty-windows-x64.zip` from the [latest release](https://github.com/LabsAmpersand/Qwerty/releases).
2. Unzip it anywhere and run `qwerty-app.exe`.
3. Windows may warn you that it doesn't know who made this. That's because we haven't paid for a certificate. Click **More info**, then **Run anyway**.

To remove it, delete the folder. Your settings are in `%APPDATA%\Qwerty`, so delete that too if you want everything gone.

## Teach it your desk

The first time you open it, Qwerty walks you through a short setup:

1. It checks that it can hear you and the room is quiet enough.
2. You pick how many spots you want.
3. You tap each one a few times so it learns the sound.
4. It tells you if two spots sound too alike.
5. You make a few noises that shouldn't count, like typing, so they don't set anything off.

It saves all this as a profile. You can keep one for each desk or microphone and switch between them.

## What a tap can do

- open an app, a file, a folder or a website
- press a key combination, like `Ctrl+Shift+M`
- take a screenshot, of everything or just one area
- run a command
- copy some text, or read it out loud
- play a sound or show a notification

You can chain a few together on one spot, and there's a **Test** button on each so you don't have to keep knocking.

Qwerty sits by the clock while it's running, and a hotkey pauses it from anywhere.

## Does it record me?

No. Qwerty listens for taps and doesn't save the sound or send it anywhere. There's no account, and it doesn't use the internet. Your profiles are plain files on your own computer.

## When it doesn't work

- "Calibrated for one microphone, but another is active": a tap sounds different on every microphone. Go through setup again, or switch to the profile you made with this one.
- "Low mic signal": move the microphone closer, or turn it up in Windows sound settings.
- "Audio samples dropped": your computer is falling behind. Close something heavy.
- Nothing happens at all: open **Diagnostics** and tap. It shows which spot it thinks you hit. If two overlap, set them up again further apart.

## Build it yourself

You need [Rust](https://rustup.rs) and the Microsoft C++ build tools.

```powershell
cargo run -p qwerty-app              # run it
cargo test --workspace               # run the tests
cargo build --release -p qwerty-app  # make target\release\qwerty-app.exe
```

`crates/qwerty-core` does the listening and learning. `crates/qwerty-app` is the Windows app around it.

## License

[Apache 2.0](LICENSE). Made by [Ampersand Labs](https://github.com/LabsAmpersand).

What would you make your desk do? Tell us on [Instagram](https://www.instagram.com/mpersandlabs/).
