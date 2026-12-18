# Origami Studio

Origami is a tool for designing and building rich,
interactive product prototypes. **Origami Studio** is the macOS|Win app: you lay out
an interface on the canvas, connect gestures, logic and animation in the patch
editor, and the engine evaluates the graph every frame and renders the result
live, so you can try an interaction on screen or on a phone and change it on the
spot.

This repository contains the source code of Origami Studio: the macOS editor,
the Core Animation renderer and the cross-platform C++ engine, and of
**Origami Viewer**, a small iOS app that plays prototypes on an iPhone or iPad and
mirrors them live from Studio.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Origami-Studio-x64.7z](../../releases) | Run installer → launch Origami Studio |
| **macOS Apple Silicon** | [Origami-Studio-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

Requires a Mac with Apple silicon running a recent version of macOS.

## Origami Viewer (iOS)

Origami Viewer lists the prototypes on the device (a bundled sample and the
`.origami` and `.diamond` files you import from Files, AirDrop or "Open in", or
save from Studio), plays them full screen, and mirrors the front document of
Origami Studio over USB. Shake the device or tap with several fingers (Settings)
to open the prototype menu: Restart, Change Scale, Share, Exit.

## License

Origami Studio is licensed under the Apache License, Version 2.0. Third-party code and the dependencies
downloaded by the build keep their own licenses.
