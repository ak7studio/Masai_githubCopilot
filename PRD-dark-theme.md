# Product Requirements Document: Dark Theme for Memory Game

## Overview
Add a dark theme option to the Memory Game web app to improve accessibility, reduce eye strain, and provide users with a modern interface choice. The feature should allow users to toggle between light and dark modes, preserve the selected theme between sessions, and apply consistent styling across all interface elements.

## Goals
- Provide a visually comfortable option for users in low-light environments.
- Maintain the existing game experience and layout.
- Keep theme switching smooth and easy to use.
- Persist theme preference using browser storage.

## Success Criteria
- Users can switch between Light and Dark themes using a visible toggle button.
- The selected theme applies immediately across the entire app, including cards, controls, modal, and best-scores panel.
- The theme preference persists after page reloads or browser restart.
- The game remains fully functional with keyboard and mouse controls in both themes.
- The theme switch is accessible and semantic.

## User Stories
1. As a player, I want a dark theme so the game is easier to view at night.
2. As a player, I want my theme choice to persist when I close and reopen the game.
3. As a player, I want the theme toggle to be easy to find and use.
4. As a player, I want the dark theme to preserve good contrast and readability.

## Requirements

### Functional Requirements
- Add a `Dark Theme` toggle control near the game controls or header.
- The toggle control should switch between Light and Dark modes instantly.
- Dark theme colors should update the page background, card faces, text, buttons, controls, modal, and score list.
- Store the selected theme in `localStorage` and load it on initialization.
- If no stored preference exists, default to Light theme.

### Non-Functional Requirements
- The toggle should be responsive and work on desktop and mobile screens.
- The theme switch logic should use CSS variables for maintainability.
- Implementation should not degrade existing performance.
- The feature should be compatible with all modern browsers supported by the current app.

### Accessibility Requirements
- The toggle button must be keyboard accessible and visible in both themes.
- Maintain strong color contrast for text and interactive elements in dark mode.
- Use ARIA labels or semantic text if needed to describe the theme toggle.

## Design

### UI Placement
- Add a theme toggle button next to the grid size selectors or within the controls panel.
- Use a simple label like `Dark Mode` or `Theme` and a switch-style button.

### Dark Theme Styling
- Background: very dark gray or near-black
- Card back: dark tone with clear contrast for question mark text
- Card front: darker panel with brightly colored emoji symbols
- Controls: darker surface with lighter text and button borders
- Modal: dark overlay with lighter dialog background and text
- Best scores list: dark background with clear separation between items

## Implementation Plan
1. Add theme variables to CSS using `:root` for Light and `body.dark-theme` for Dark mode.
2. Add a theme toggle button to the HTML interface.
3. Add JavaScript logic to:
   - read theme preference from `localStorage`
   - apply the saved theme on page load
   - switch themes when the toggle is used
   - save the new preference to `localStorage`
4. Test the theme toggle in both `4x4` and `6x6` game modes.
5. Validate that the timer, rating, modal, and best scores visuals remain clear.

## Edge Cases
- If localStorage is unavailable, the theme toggle should still work for the current session.
- If the browser defaults to a dark system theme, the app should still start in Light mode unless the user explicitly selected Dark.
- Ensure the theme toggle does not interfere with keyboard focus styles.

## File Deliverables
- `PRD-dark-theme.md` (this document)
- Update `memory-game.html` with theme toggle UI and styling logic
- Optional: add comments in code to explain theme persistence behavior

## Notes
This feature is intended as an incremental enhancement; it should preserve the existing game rules and controls while improving the visual user experience.
