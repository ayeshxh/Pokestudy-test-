# PokéStudy — updated test build

A Pokémon-inspired study companion. This is a **test build**; keep the original live site untouched until the test version has been checked.

## What's updated in this build

- Timer progress bar with elapsed/remaining time and completion percentage.
- First-run onboarding now requires choosing a trainer and a starter Pokémon; choices are saved in the local profile.
- Animated Pokédex opening: the device lid flips open, a scan-light sweeps across the screen, and the species profile reveals itself each time a profile is opened.
- A short, original electronic Pokédex-style opening sound (not the copyrighted Pokémon theme).
- Clickable Pokémon entries with expanded species profiles:
  - Official artwork, Pokédex number and name
  - Types, abilities, height and weight
  - English Pokédex description and habitat where available
  - Base stats
  - Evolution-family chain
  - Seen/caught status

Pokédex profile information is fetched from PokéAPI, so an internet connection is required. Some species may have incomplete habitat or evolution information in the source data.

## Existing app features retained

The build retains the existing study timer, subjects, trainer XP, encounter/catching flow, Poké Balls, companion selection, Pokédex collection, study history, streaks, badges, sound area, and local backup/restore.

## Important: what is not implemented yet

This build does **not** yet implement full turn-based Pokémon battles, individual Pokémon XP/evolution progression, trainer-character battle representation, a rewards/Bag interface, or automatic cloud synchronisation. Those require additional gameplay and data-model work and should be developed and tested as separate milestones. The scenery has not been replaced with an explorable RPG world.

## Publish to the test GitHub Pages site

1. Open the separate test repository (not the live PokéStudy repository).
2. Upload `index.html` and `README.md` to the repository root, replacing the existing test files.
3. Commit the changes.
4. Open **Settings → Pages** and confirm the test branch and `/(root)` are selected.
5. Wait for GitHub Pages to deploy, then hard-refresh the test URL.

## Save-data safety

The app's existing browser save key and legacy save structure are retained. This build does not intentionally clear or replace local progress. Before testing any version, use PokéStudy's Backup/Export function and keep the downloaded JSON somewhere safe.

Cloud saves are not automatically merged by this update. Do not manually edit Firestore documents or overwrite the live site as part of this test.

## Requirements

- A modern browser.
- Internet access for PokéAPI data and Pokémon artwork.
- Audio starts only after the user clicks a Pokédex entry, due to browser autoplay restrictions.

PokéStudy is an unofficial fan-made study project and is not affiliated with Nintendo, Game Freak, or The Pokémon Company.


## PokéStudy progression update

- Trainer XP remains separate from individual Pokémon XP.
- Study-session XP is awarded to the currently selected study partner.
- Existing profiles are migrated with an empty individual Pokémon XP ledger; previous trainer XP is preserved and is not silently reassigned to a Pokémon.
- The interface has a refreshed Pokémon Center-inspired visual theme. This build does not yet include the planned turn-based battle engine or branching evolution choices.
