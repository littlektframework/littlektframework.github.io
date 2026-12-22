---
title: Headless
permalink: /docs/0.13.0/debugging/headless
---

On the JVM, a game can run without a window. Frames are drawn to a texture and only run when asked for, which makes it easy to test a game or take pictures of it.

## Running a Game

Pass the properties, the game and a script that drives it. The game is released once the script ends.

```kotlin
runHeadless({ width = 1280; height = 720 }, { MyGame(it) }) {
    step(60) // runs 60 frames
    press(Key.SPACE)
    capture("shots/jump.png")
}
```

## Time

Each frame moves the game forward by `frameTime`, no matter how long it takes to run. `now()` and `delay` on the rendering thread follow the same clock.

```kotlin
runHeadless({ frameTime = 1.seconds / 30 }, { MyGame(it) }) {
    step(30) // one second in the game
}
```

## Skipping Ahead

Run frames without drawing them to get further into the game sooner. Only drawing done with `renderFrame` is skipped.

```kotlin
skip(600)
```

## Waiting

Assets load in real time, so wait for them instead of a number of frames.

```kotlin
stepUntil { game.loaded }
```

## Input

```kotlin
press(Key.A, frames = 10)
click(100f, 200f)

input.keyDown(Key.W)
input.moveTo(300f, 200f)
step(30)
input.keyUp(Key.W)
```

Gamepads aren't supported.

## Reading Frames

`capture` returns the last drawn frame as a `Pixmap`, or saves it when given a path.

```kotlin
val pixmap = capture()
capture("shots/menu.png")
```

## Text Scripts

A game can also be driven by text, so it doesn't need to be built again for each change.

```kotlin
runHeadless(game = { MyGame(it) }) {
    runScript(File("script.txt").readText())
}
```

```
wait 2
step 60
press SPACE 10
click 100 200
skip 600
shot shots/menu.png
```

`wait` runs frames for a number of real seconds, such as for assets to load.

Add commands of your own by name. They're called with the rest of the line.

```kotlin
runScript(text, mapOf("map" to { name -> game.openMap(name) }))
```

## Storage & Audio

Audio is silent and `kvStorage` is only kept in memory. Set `storageDir` to save it to a directory.
