<h1 align="center">Janken</h1>

<p align="center"><b><i>A rock-paper-scissors game built with SwiftUI.</i></b></p>

<p align="center"><img src="docs/assets/game-mockup.png" width="300" alt="Actual Janken iPhone simulator game with emoji opponent, scores and three move buttons"></p>

*Screenshot of the original game running in the iPhone 17 simulator (iOS 27.2), after two successful rounds, presented in a custom iPhone mockup made in Figma.*

## Overview

An early iOS learning project from 2021. Play rock, paper or scissors against a randomized computer opponent. Each round updates the player or opponent score, reveals the opponent's move, and shows the outcome.

- Choose a move using one of the three emoji buttons.
- Continue after the win, loss or draw alert.
- Reset the scores using the navigation bar button.

The implementation in [ContentView.swift](Janken/ContentView.swift) uses SwiftUI state for the score and opponent's choice. Each round resets the opponent's state:

```swift
func reset() {
    thinking = true
    botChoice = Int.random(in: 0...2)
}
```

## Run locally

```sh
git clone https://github.com/riceset/Janken.git
cd Janken
open Janken.xcodeproj
```

Select Janken and an iOS simulator. The original project targets iOS 14; for the fresh capture, the local deployment target was raised to iOS 15 for the current Xcode SDK, with no changes to the Swift game code.

[MIT License](LICENSE).
