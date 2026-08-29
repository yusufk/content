<!--
title: "ZoomacIt: ZoomIt for the Mac"
date: 2026-08-29
tags: [macos, swift, tools, opensource, vibecoding]
-->

> *This post was written with AI assistance. The ideas and the work are mine; the words were shaped collaboratively with an AI writing partner.*

# ZoomacIt: ZoomIt for the Mac

![ZoomacIt](https://raw.githubusercontent.com/yusufk/ZoomacIt/main/images/banner.png)

ZoomIt is a presenter's superpower on Windows. Freeze the screen, zoom in, draw arrows, type live. macOS has never had a proper equivalent. ⌘+ zooms the whole screen accessibility-style, but there's no freeze-and-annotate, no live zoom, no quick snip workflow.

So I built one. [ZoomacIt](https://github.com/yusufk/ZoomacIt) is a menu-bar app that brings the ZoomIt experience to the Mac.

It didn't start from scratch. There was already an open-source project, [07JP27/ZoomacIt](https://github.com/07JP27/ZoomacIt), with a solid foundation (still zoom, draw, break timer), and I contributed several features to it. That project was later archived after Microsoft released an official [ZoomIt for Mac](https://github.com/microsoft/ZoomitForMac). The official app is worth a look if it covers what you need. I wanted to keep my own version with the exact feature set and feel I was after, so I carried my fork forward.

## What it does

- **Live Zoom**: real-time screen magnification via ScreenCaptureKit's `SCStream` at 60fps. Videos keep playing, terminals keep scrolling. Zero-copy rendering through IOSurface.
- **Draw & annotate**: pen and shape tools with contextual cursors that reflect your active colour and size.
- **DemoType**: paste your demo commands into a dialog and it types them character-by-character into whatever app had focus. Perfect for live coding demos where you don't want a typo derailing you.
- **Snip**: region screenshot to clipboard or a Desktop file, with a floating thumbnail you can click to reveal in Finder.
- **Break Timer**: a countdown for workshop breaks.

No Dock icon, driven entirely by hotkeys, built in pure Swift 6 + AppKit with zero external dependencies. Screen Recording is the only permission it needs.

![ZoomacIt menu bar](https://raw.githubusercontent.com/yusufk/ZoomacIt/main/images/app_bar.png)

## The part that's actually hard: shipping

Writing the features was the fun bit, and honestly the fast bit. The AI handled the ScreenCaptureKit boilerplate, the Carbon hotkey registration, the AppKit cursor management, all the fiddly platform plumbing that would normally take days of documentation diving. I focused on UX decisions and testing.

*Distributing* a Mac app is where the real friction lives:

- **Gatekeeper**. An ad-hoc-signed app triggers the "Apple could not verify this is free of malware" wall. ZoomacIt ships with a Homebrew cask that strips the quarantine flag on install, so `brew install --cask zoomacit` just works.
- **Homebrew on a personal tap**. Modern Homebrew now refuses casks from an untrusted third-party tap until you run `brew trust`. Small thing, easy to miss, breaks every new user's first install if the docs don't mention it.
- **Universal binaries**. This one bit me. The first release built fine on a CI runner and installed cleanly, then failed to launch on Intel Macs with "incorrect executable format". The runner was Apple Silicon, so the build was arm64-only. The fix was to force `ARCHS="arm64 x86_64"` and, the belt-and-braces part, add a CI step that runs `lipo -archs` and fails the release unless both architectures are present. A broken artifact should never be publishable twice.

None of that is glamorous. All of it is the difference between "I made a thing" and "you can install the thing".

## Try it

```bash
brew tap yusufk/tap
brew trust yusufk/tap
brew install --cask zoomacit
```

Or grab the DMG from [Releases](https://github.com/yusufk/ZoomacIt/releases/latest).

## Links

- [ZoomacIt on GitHub](https://github.com/yusufk/ZoomacIt)
- [Documentation](https://yusuf.kaka.co.za/ZoomacIt/)

#macos #swift #tools #opensource #vibecoding
