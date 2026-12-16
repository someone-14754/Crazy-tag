# Crazy Tag

A browser/HTML game project with PlayFab integration and role management tools.

## How to Play

### Option 1: Play in Browser (GitHub Pages)
* Open the live game link once GitHub Pages is enabled for the `main` branch (e.g., `https://someone-14754.github.io/Crazy-tag/`).

### Option 2: Run Locally
1. Click **Code > Download ZIP** on the repository page and extract the folder.
2. Open the main `.html` file (such as `index.html`) in your web browser.
3. *(Optional)* If your browser blocks local assets or scripts over `file://`, run a local server in the project folder (for example, using the VS Code **Live Server** extension or `npx serve`).

## Controls & Role Tag Panel

* **`Ctrl + Alt + 1`**: Toggle the PlayFab Role Tags popup panel (`Owner`, `Admin`, and `Mod` tags via PlayFab Server API).
* **`Esc`**: Close the popup panel.

> **Security Note:** Never expose a PlayFab Developer Secret Key (`X-SecretKey`) in public client-side code or hosted pages that regular players can inspect. Keep admin/role tools restricted to private or local admin use.

## Setup (PlayFab)

1. Create a title in **PlayFab Game Manager** and note your **Title ID**.
2. Go to **Project Settings > Secret Keys** if using Server API calls in an admin tool.
3. Enter your **Title ID**, **Secret Key**, and target player's **PlayFab ID** in the panel to assign or remove `Owner`, `Admin`, or `Mod` tags.

## Project Structure

* `index.html` — Main game / page file *(update if your entry file has a different name)*.
* `playfab-tag-panel.html` — Standalone popup panel for managing PlayFab role tags.

## Credits / License

Add your credits, controls list, and license information here.
