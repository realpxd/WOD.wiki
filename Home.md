# Whispers of Deception - Mute & Pursuit

## Overview

**Project Name:** Whispers of Deception - Mute & Pursuit

**Development Tools:**
- Android Studio
- Java
- Firebase (Authentication and Realtime Database)
- Agira Voice SDK

**Development Duration:** 2 Weeks

## Description

Whispers of Deception is an Android gaming app that combines voice-based interactions and social deduction gameplay. The game takes place in a single room accommodating a maximum of 10 players. Within this room, there are 5 different radio servers where players are randomly placed. One player among them is an imposter with the goal of eliminating other players by vocally declaring 'kill PlayerName'. The challenge for the other players is to navigate through the radio servers, communicate through voice chat, and identify the imposter based on spoken 'kills'.

## Key Features

### [Splash Screen (MainActivity.java)](link-to-source-code)
- Displays a splash screen when the app is launched.

### [User Signup (playerData.java)](link-to-source-code)
- Allows users to enter a username and sign up.
- Validates username input, checks for internet connectivity, and ensures a minimum username length of 4 characters.
- Utilizes Firebase Authentication for anonymous user signup.

### [Home Screen (home.java)](link-to-source-code)
- Provides options to host/join a room and change settings.
- Checks user authentication status using Firebase.
- Initiates background music through AudioService.

### [Room Selection (rooms.java)](link-to-source-code)
- Displays multiple rooms where users can join.
- Utilizes Firebase Realtime Database to manage rooms and players.
- Implements a token builder (app.java) to generate unique tokens for room access.

### [Playground (playground.java)](link-to-source-code)
- Represents the actual gameplay area.
- Implements the social deduction game mechanics.
- Enables voice chat and player interactions within radio servers.

### [Token Builder (app.java)](link-to-source-code)
- Generates unique tokens for room access.
- Used in the room creation process.

### [Background Music (audioservice.java)](link-to-source-code)
- Runs in the background to provide music during gameplay.
- Utilizes Android Service for background execution.

## Firebase Integration

- **Authentication:**
  - Utilizes Firebase Authentication for user signup.
  - Implements anonymous user signup for a seamless gaming experience.

- **Realtime Database:**
  - Manages rooms and player information.
  - Supports dynamic room creation and player interaction.

## Project Architecture

### Development Timeline

- **Week 1: Project Setup and Design**
  - Setup Android Studio project.
  - Design app layout and UI components.
  - Implement user authentication with Firebase.

- **Week 2: Gameplay Mechanics and Optimization**
  - Develop the core gameplay mechanics.
  - Integrate voice chat functionality.
  - Optimize code for performance.

### Source Code Structure

- **[Link to GitHub Repository](https://github.com/realpxd/WOD)**
- **[MainActivity.java Source Code](link-to-source-code)**
- **[playerData.java Source Code](link-to-source-code)**
- **[home.java Source Code](link-to-source-code)**
- **[rooms.java Source Code](link-to-source-code)**
- **[playground.java Source Code](link-to-source-code)**
- **[app.java Source Code](link-to-source-code)**
- **[audioservice.java Source Code](link-to-source-code)**

## Conclusion

Whispers of Deception offers an engaging and interactive gaming experience with a focus on voice-based interactions and social deduction gameplay. The combination of Android Studio, Java, Firebase, and Agira Voice SDK ensures a smooth and immersive gaming environment. The project successfully reached completion within a tight timeframe of 2 weeks, delivering a unique and enjoyable gaming app for Android users.

Feel free to explore the [source code](link-to-repository) for more details on the implementation.