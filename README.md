# Tasseer — How to run this site

This is a static website (HTML/CSS/JS). There is no `package.json` in the project, so `npm run start` will fail.

## Quick (no tools needed)
- Open `index.html` in your browser (double-click or `File → Open`).

## Recommended: local static server
Run a local static server to avoid CORS/file protocol issues and to ensure scripts and assets load correctly.

### VS Code (Live Server extension)
- Install the *Live Server* extension.
- Open the project folder in VS Code and click "Go Live" in the status bar.
- Or run the `Live Server: Open with Live Server` command.

### Python 3 (built-in)
From the project root directory, run one of:

```bash
python -m http.server 8000
# or (Windows)
py -3 -m http.server 8000
```
Then open: http://localhost:8000

### Node (if Node.js is installed)
Use `npx` to run a simple static server:

```bash
npx http-server -p 8000
# or
npx serve
```

Then open: http://localhost:8000

## Why `npm run start` failed
There is no `package.json` in this folder, so `npm` cannot find a `start` script. If you want, I can add a minimal `package.json` with a `start` script that runs `http-server`.

---
If you want, I can start a local server now in this environment (Python or `npx`). Which option do you prefer?