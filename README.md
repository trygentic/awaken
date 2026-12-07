# Awaken

Awaken runs AI-driven characters inside games: companions, allies and enemies that decide for themselves what to do. It is a desktop app from Trygentic, Inc. and it is in beta.

This repository holds the release notes and the license for the public builds. It does not hold source code.

## Install

Awaken is installed and started through the Unrest launcher. Download Unrest from [unrest.ai/download](https://www.unrest.ai/download), sign in, and install Awaken from the list of apps.

Awaken checks that Unrest is running and signed in. Started any other way, or after you sign out of Unrest, it shows a message and stops. Unrest stays in the system tray when you close its window, so it does not have to stay on screen while you play.

## What it does in this beta

- DamnationX 1.6.0 beta 13 and later use Awaken for hired companions when it is installed. The Companion AI setting in the DamnationX launcher chooses between Awaken and the built-in behaviour. Without Awaken, companions use the built-in behaviour.
- An overlay window sits over a game and shows what each character is doing and why.
- A tray icon keeps Awaken running in the background.

## Platforms

Windows 10 or later (x64), macOS on Apple Silicon, and Linux (x64 and ARM64) with glibc 2.39 or later, such as Ubuntu 24.04.

On Windows, Awaken needs the Microsoft Visual C++ Redistributable 2015-2022 (x64). Most gaming PCs already have it; if Awaken does not start and Windows names `VCRUNTIME140.dll` or `MSVCP140.dll`, install it from [Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## License

Awaken is distributed in binary form under the Awaken Runtime License in [LICENSE.md](LICENSE.md). In short: personal, non-commercial use is free. Commercial use needs a paid Trygentic subscription. Hosting it for others, running it at scale or including it in a product you distribute needs a signed agreement with Trygentic. You may not redistribute it, extract its models or decision logic, or bypass its license checks. The license text governs; this summary does not replace it.

Third-party components keep their own licenses, which are listed in the notices shipped with the app.

## Problems and feedback

Report problems on the [Issues](https://github.com/trygentic/awaken/issues) page. Do not attach game data files.
