# Cobalt2 Steel Theme

This directory contains the source for the Cobalt2 Steel VS Code theme.

## How to use

### Option 1: Direct JSON usage (Recommended)
Since the environment runs Node.js 18, generating a VSIX installer automatically is difficult because the packaging tools now require Node.js 20+.

**To use the theme immediately:**
1. Copy the content of the file: `themes/cobalt2-steel.json`.
2. In VS Code, open the **Command Palette** (`Ctrl+Shift+P` or `Cmd+Shift+P`).
3. Type **"Preferences: Open Settings (JSON)"**.
4. Remove the `{` and `}` from the file you copied, and paste the properties inside your `settings.json`, specifically inside `workbench.colorCustomizations` if you want to keep them separate, or just standard settings.

**Actually, the easiest way for a single file theme:**
1. Copy `themes/cobalt2-steel.json` content.
2. Search for a generic "Theme Loader" extension or:
   - Create a folder `~/.vscode/extensions/cobalt2-steel/themes/`
   - Place the `cobalt2-steel.json` there.
   - Create a `package.json` in `~/.vscode/extensions/cobalt2-steel/` (like the one in this folder).
   - Restart VS Code.

### Option 2: Build VSIX (Requires Node.js 20+)
If you update your Node.js to version 20 or later, you can build the installer:

1. Open this directory in your terminal.
2. Run:
   ```bash
   npx @vscode/vsce package
   ```
3. This will generate a `.vsix` file.
4. Install it in VS Code via "Extensions: Install from VSIX...".
