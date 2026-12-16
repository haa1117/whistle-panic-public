# Technical Case Study

## Context

Whistle Panic turns listening for a pressure cooker into an arcade game.

## Goal

Simple to start, tense at speed, and fair.

## Approach

Separate the timing rules from presentation and test both.

## Key decisions

- **Timing rules as pure logic.** cooker state, readings, difficulty, spawning and scoring are plain Dart, separate from the Flame rendering.
- **Screens verified by rendered references.** golden tests render key screens and compare them with stored references.
- **Tuning without shipping.** game tuning is kept in one place and remote configuration is wired in.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| Game | Flame |
| State | Riverpod |
| Services | Firebase including Remote Config, in-app purchase, vibration |
