# Four Portraits, One Story

An interactive, single-file browser game exploring the distinct themes, narratives, and perspectives of the four Gospels—**Matthew**, **Mark**, **Luke**, and **John**. Built with zero external dependencies using vanilla HTML, CSS, and JavaScript inside a self-contained `index.html` file.

---

## Overview

Each of the four Gospels highlights a unique portrait of Jesus's life and ministry. Rather than relying on a single generic quiz format, **Four Portraits, One Story** pairs each Gospel with a game mechanic tailored to its narrative focus:

| Gospel | Mini-Game | Narrative Focus | Core Mechanic |
| :--- | :--- | :--- | :--- |
| **Matthew** | *The Royal Scroll* | King & Teacher • Prophecy Fulfilled | Two-column matching linking Old Testament prophecies to Matthew scenes |
| **Mark** | *Immediately!* | Servant of Action • Speed & Secrecy | Timed binary sprint (*"Tell No One"* vs. *"Go & Tell"*) |
| **Luke** | *Table for the Overlooked* | Savior of All • Mercy & Outsiders | Interactive banquet seating puzzle matching guests to their stories |
| **John** | *Signs & Reflections* | Divine Son • *"I Am"* & Deep Encounters | 3-piece triad builder grouping *"I Am"* statements, signs, and figures |
| **Finale** | *The Four-Witness Harmony* | Cross-Gospel Synthesis | Bonus challenge unlocked after completing all four Gospels |

---

## Features

* **Single-File Architecture:** All markup, styles (`<style>`), and game logic (`<script>`) live inside `index.html`—no separate asset folders, bundlers, or build tools required.
* **Four Distinct Mini-Games + Unlockable Finale:** Earn stars across all four Gospel wings to unlock *The Four-Witness Harmony Finale*.
* **Passage Context & Reflection Modals:** Completing any round opens a summary modal featuring key scripture references, narrative context, and a reflection prompt—revisitable anytime from the Hub via the **Reflection** button.
* **Automatic Progress Saving:** Uses browser `localStorage` to preserve earned stars and completed rounds across sessions, with a one-click **Reset** option.

---

## Project Structure

```text
gospel-game/
├── index.html      # Self-contained HTML, CSS, and JavaScript for the full game
└── README.md       # Project documentation