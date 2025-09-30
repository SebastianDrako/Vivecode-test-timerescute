# Vivecode-test-timerescute

Project: Time Recute - Time Awareness App
This document outlines the user cases, project requirements, and project instructions for "Time Recute," a mobile application developed with Flutter and Dart. The app is designed to assist individuals who have lost their ability to perceive time but retain a strong sense of rhythm.
User Cases
The following user cases describe how different features of the app will be utilized by a target user.
1. Maintaining a Sense of Rhythm and Pace (Metronome)
 * Goal: The user needs a consistent, rhythmic beat to help structure their activities and maintain an internal pace.
 * Actions:
   * The user opens the Metronome feature.
   * The user selects a BPM (Beats Per Minute) from the predefined list: 30 (Slow), 60 (Normal), 120 (Fast), 180 (Super Fast), or 240 (On Fire).
   * The user starts the metronome.
   * The app plays a 4/4 beat with a distinctive, configurable sound for the first beat (1/4) and a standard, configurable beep for the remaining beats (2/4, 3/4, 4/4).
   * The app visually displays the beat using dots to show the current quarter-note position.
   * The user can adjust the volume, frequency, duration, and effects of both the first beat sound and the standard beep.
   * The user navigates to another app or locks their phone, but the sound persists in the background.
2. Being Alerted to Specific Time Intervals (Read Aloud Points)
 * Goal: The user needs to be aware of the passage of time at regular, predefined intervals without constantly checking a clock.
 * Actions:
   * The user opens the Read Aloud Points configuration.
   * The user selects one or more of the following time intervals to trigger an alert: Every Minute, Every 5 Minutes, Every 15 Minutes, Every 30 Minutes.
   * For each selected interval, the user configures the desired alert actions (which can coexist):
     * Beep/Sound: Choose a sound and configure its volume, frequency, duration, and effects.
     * Speak a Word: Choose the local TTS (Text-to-Speech) service to say a specific word (e.g., "Alert," "Pause"). The user selects the language from available local TTS languages.
     * Read Aloud the Time: Choose the local TTS service to say the current time (e.g., "It's three o'clock"). The user selects the language (currently only Spanish is available for reading time).
   * The user can choose all three options simultaneously.
   * When an alert triggers, the actions execute in the following fixed sequence: 1. Beep/Sound, 2. Speak a Word, 3. Read Aloud the Time.
   * The user navigates to another app or locks their phone, but the sound alert functionality persists in the background.
Project Requirements
A. Core Functional Requirements
 * Metronome Feature:
   * Must provide \text{BPM} options: 30, 60, 120, 180, 240.
   * Must play a 4/4 rhythm.
   * Must visually display the beat using dots representing the quarter notes.
   * Must support distinct sounds for the 1/4 beat and the 2/4, 3/4, 4/4 beats.
   * Sound Persistence: Must function correctly and persist its sound output when the app is in the background or the device is locked.
 * Read Aloud Points Feature:
   * Must allow selection of trigger intervals: Every Minute, Every 5 Minutes, Every 15 Minutes, Every 30 Minutes.
   * Must allow any combination of the following three alert actions:
     * Sound/Beep: Configurable sound.
     * Speak a Word: Uses local \text{TTS} to speak a custom word.
     * Read Aloud Time: Uses local \text{TTS} to speak the current time.
   * The execution order of multiple selected actions must be: Sound \rightarrow Speak Word \rightarrow Read Time.
   * Language Support: The Speak a Word feature must show and use all local \text{TTS} languages. The Read Aloud Time feature must initially only support and display Spanish for reading the time.
   * The time must be read using a configurable \text{TTS} format like: "its $time".
   * Alert Persistence: The time-based alert system must function correctly and persist its sound output when the app is in the background or the device is locked.
B. Configuration Requirements
 * Sound Configuration (Metronome & Read Aloud Beep):
   * All configurable sounds (including the 1/4 beat and standard beep) must allow user adjustment of volume, frequency, sound duration, and effects (e.g., reverb, delay - implement a minimum of two basic effects).
 * \text{TTS} Configuration (Read Aloud Points):
   * The user must be able to select the specific \text{TTS} engine language for both the "Speak a Word" and "Read Aloud Time" options from the available local device languages.
C. Technical and System Requirements
 * Platform: Flutter/Dart for cross-platform mobile application development.
 * Permissions: The application must correctly request and be granted all necessary system permissions to ensure background audio playback and \text{TTS} functionality while the app is not in the foreground. This typically includes, but may not be limited to, background audio execution.
Project Instructions
A. Architecture and Setup
 * Project Initialization: Create a new Flutter project named time_recute.
 * State Management: Implement a robust state management solution (e.g., Provider, Riverpod, Bloc) to handle the complex configurations and persistence of background services.
 * Audio Engine: Research and select a suitable Flutter plugin for high-precision, low-latency audio playback for the metronome. A background audio package will be required for persistence.
 * \text{TTS} Engine: Utilize a \text{TTS} plugin that can correctly query available device languages and allow for custom speech input.
B. Implementation Steps (Phased)
 * Phase 1: Metronome Core:
   * Implement the basic 4/4 rhythmic logic and \text{BPM} selection.
   * Implement basic sound playing for the beats.
   * Create the \text{UI} for \text{BPM} selection and the visual dot display.
 * Phase 2: Sound Configuration & Persistence:
   * Implement the configuration options for volume, frequency, duration, and effects for both beat sounds.
   * Integrate the background service to ensure the metronome sound continues when the app is minimized or the screen is locked. Thoroughly test background persistence on both \text{Android} and \text{iOS}.
   * Implement the system to request necessary background permissions.
 * Phase 3: Read Aloud Points - Core Logic:
   * Implement the logic to track time and trigger events at the selected intervals (e.g., using a background timer service).
   * Create the configuration \text{UI} for selecting the intervals.
 * Phase 4: Read Aloud Points - \text{TTS} & Sound Integration:
   * Integrate the \text{TTS} plugin.
   * Implement the "Speak a Word" feature, querying and displaying available local languages.
   * Implement the "Read Aloud Time" feature, ensuring the logic for formatting and speaking the time is ready, initially hardcoded for Spanish.
   * Implement the \text{UI} to select the combined alert actions and configure the alert sound.
   * Enforce the fixed action order: Sound \rightarrow Speak Word \rightarrow Read Time.
   * Integrate the background service for the time alerts.
C. Quality Assurance
 * Verify that all sound and \text{TTS} output is correctly persisted in the background.
 * Ensure \text{TTS} language selection correctly filters and uses available local device languages.
 * Test all \text{BPM} settings for accuracy.
 * Test all sound configuration settings (volume, frequency, duration, effects) on both metronome beats and alert sounds.
