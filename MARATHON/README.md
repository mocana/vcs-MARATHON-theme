# MARATHON

A high-contrast dark theme for VS Code and Cursor. Features a pure black background with neon green and bright blue/violet accents. Optimized for CSS, SCSS, PHP, and JavaScript.

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Neon Green | `#c2fe0c` | Keywords, selectors, accents |
| Black | `#000000` | Backgrounds |
| White | `#ffffff` | Primary text |
| Bright Blue/Violet | `#5200ff` | Bracket levels only |
| High-Contrast Purple | `#c084ff` | Functions, links, selection |
| Medium Gray | `#8e8e8e` | Comments, secondary UI |

---

## Installation

### Method 1: Install from folder (development / local use)

1. Copy the entire MARATHON folder to your VS Code/Cursor extensions directory:
   - **macOS/Linux**: `~/.vscode/extensions/` (VS Code) or `~/.cursor/extensions/` (Cursor)
   - **Windows**: `%USERPROFILE%\.vscode\extensions\` or `%USERPROFILE%\.cursor\extensions\`
2. Create a folder named `marathon-theme-1.0.0` (or `publisher.marathon-theme-1.0.0`) inside the extensions directory
3. Copy `package.json`, `themes/`, and `README.md` into that folder
4. Restart VS Code/Cursor
5. Open **File > Preferences > Color Theme** (or `Cmd+K Cmd+T` / `Ctrl+K Ctrl+T`) and select **MARATHON**

### Method 2: Package and install via VSIX

1. Install the VS Code Extension Manager:
   ```bash
   npm install -g @vscode/vsce
   ```
2. From the MARATHON folder, run:
   ```bash
   vsce package
   ```
3. This creates `marathon-theme-1.0.0.vsix`
4. In VS Code/Cursor: **Extensions** view → `...` menu → **Install from VSIX...** → select the `.vsix` file
5. Restart and select the MARATHON theme

### Method 3: Extension Development Host (testing only)

1. Open the MARATHON folder in VS Code/Cursor
2. Press **F5** to launch a new window with the extension loaded
3. In the new window: **File > Preferences > Color Theme** → select **MARATHON**
4. Theme changes in the source files apply live when you save (no restart needed)

---

## Testing

1. **Launch the theme**: Use Method 3 (F5) for fastest iteration, or Method 1/2 for a persistent install
2. **Select the theme**: `Cmd+K Cmd+T` (macOS) or `Ctrl+K Ctrl+T` (Windows/Linux) → choose **MARATHON**
3. **Verify workbench**: Check Activity Bar, Side Bar, tabs, status bar, and editor background use black with neon green and white accents
4. **Verify syntax highlighting** by opening sample files:
   - **CSS**: Selectors in neon green, properties in white, values in warm yellow
   - **SCSS**: Variables (`$var`), mixins, nesting colors
   - **PHP**: `<?php ?>` tags in neon green, functions in bright blue
   - **JavaScript**: Keywords in neon green, strings in yellow, functions in blue
5. **Check contrast**: Ensure text is readable; selection highlight should be visible
6. **Scope inspector** (optional): `Cmd+Shift+P` → **Developer: Inspect Editor Tokens and Scopes** to debug any token that doesn’t match expectations

---

## License

MIT
