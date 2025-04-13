# Welcome to the Venom Framework Wiki!

Welcome to the official documentation for Venom, a Spigot/Bukkit framework designed to streamline and structure the development of Minecraft game modes and minigames.

## What is Venom?

Venom aims to accelerate your development process by providing a solid foundation built upon established design patterns and powerful libraries like Google Guice for Dependency Injection. It handles much of the common boilerplate associated with game lifecycles, player management, configuration, and more, allowing you to focus on the unique logic and features of your game.

**Core Goals:**

* **Structure & Modularity:** Enforce a clear separation of concerns using concepts like `GameBehaviour`, `GamePhase`, and Dependency Injection.
* **Reusability:** Offer built-in components for common tasks like team management, map loading, cooldowns, and internationalization.
* **Developer Experience:** Reduce boilerplate code and simplify complex tasks through convention and well-defined APIs.
* **Maintainability:** Promote cleaner, more testable code through Dependency Injection and clear interfaces.

## Key Features & Concepts

Venom is built around several core components and features. Explore the wiki using the sidebar or the links below to learn more:

* **Game Structure:** Understand the fundamental building blocks:
    * [`GameContext`](Understanding-the-GameContext): The central hub holding all game state and services.
    * [`GameBehaviour`](Game-Behaviour): Defines the overall lifecycle and initialization for your game mode.
    * [`GamePhase`](Game-Phases): Represents distinct stages within your game (Lobby, Ingame, etc.).
* **[Dependency Injection](Dependency-Injection):** Leverage Google Guice for automatic dependency management using annotations like `@Inject` and `@Singleton`.
* **Configuration:** Easily manage settings:
    * [`game.yml`](game.yml-Configuration): Configure core game parameters.
    * [Map Configuration](Map-Configuration): Define map-specific settings like spawns.
* **Player & Teams:** Manage players and optional teams:
    * [`GamePlayer`](Game-Player): An enhanced wrapper around Bukkit's Player.
    * [Team System](Team-System): Built-in support for team colors, management, and balancing.
* **Map System:** Handle map loading and management:
    * [Map Loading & `MapPool`](Map-Loading-and-MapPool): Flexible system for loading maps from various sources.
* **[Internationalization (i18n)](Internationalization-(i18n)):** Easily support multiple languages in your game messages.
* **[Built-in Features](Built-in-Features):** Utilities for common tasks:
    * Cooldowns
    * Countdowns
    * Interactive Hotbar Items
* **[Event System](Event-System):** Utilize Venom's custom events to hook into specific game lifecycle moments.

## Getting Started

The best way to start developing with Venom is by setting up the core of your game:

1.  **Learn how to create the `GameContext`:** This is the heart of your application. See the **[Creating a `GameContext`](Creating-a-GameContext)** page.
2.  **Understand the `GameContext`:** Dive deeper into what the `GameContext` provides on the **[Understanding the `GameContext`](Understanding-the-GameContext)** page.
3.  **Explore Configuration:** Familiarize yourself with the **[`game.yml` Configuration](game.yml-Configuration)**.

## Navigating the Wiki

Use the **sidebar** on the right (or left, depending on your view) to navigate through the different topics. The documentation aims to cover everything from core concepts to specific components and customization options.

We hope this framework helps you build amazing Minecraft experiences!