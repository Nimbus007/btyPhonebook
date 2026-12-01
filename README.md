# Call Tree: State Phone Directory (btyPhoneBook)

Shared phone directory: State > Region > Office > Extensions. Anyone with the link can view and edit, and changes show up live for everyone. Selecting an office moves the map background to its address.

## What is in this folder
- `index.html`: the whole site (your Firebase settings are already inside)
- `images/`: the company logos used on each state card
- `database.rules.json`: Firebase security rules
- `README.md`: this file

## Set up Firebase (one time)
Project: `btyphonebook` (already created).
1. **Realtime Database**: Build > Realtime Database. If you haven't created it yet, create it in locked mode (you already chose Singapore).
2. **Anonymous sign-in**: Build > Authentication > Sign-in method > enable **Anonymous**.
3. **Rules**: Realtime Database > Rules tab. Paste the contents of `database.rules.json` and click **Publish**.
4. **Allowed domain**: Authentication > Settings > Authorized domains > **Add domain** > `YOURUSERNAME.github.io`.

You do not need the `import { initializeApp } from "firebase/app"` snippet. That is for projects built with npm; this site loads Firebase directly.

## Publish on GitHub
1. Create a repository and upload **everything in this folder**, including the `images` folder.
2. Settings > Pages > Deploy from a branch > `main` and `/ (root)` > Save.
3. Your link: `https://YOURUSERNAME.github.io/REPO-NAME/`

The first person to open the site fills the database with the states and offices from your screenshots. If you see the old sample data (Anchorage, Seattle...), open Realtime Database in the Firebase console, delete the `calltree` node, then reload the site.

## Adding addresses, phone numbers and people
1. Click **Edit mode**.
2. Pick an office, click **Edit office**, and fill in the phone, softphone extension and **Office address**.
3. Click **+ Add person** to list who holds each extension.

The map background goes to the office address. If the address is empty it searches by office name and state, which often finds the clinic. For the most accurate pin, enter the full street address.

## Map buttons
- **Map background: On/Off**: turns the map behind the page on or off (saved per browser).
- **Explore map**: hides the directory so you can drag and zoom the map. Use **Back to directory** to return.
- **Open in Google Maps** (in the office box): opens the location in a new tab.

## Logos and colors
- Edit a state, then use **Logos** (one per line: `Name | images/file.png`) and **Page background color**.
- To add a logo, put the image file in the `images` folder in GitHub, then reference it as `images/yourfile.png`.
- The included logos were cut from your screenshots, so some are small or soft. Replace them with the original files when you have them (same file name, or update the Logos list).

## Security: please read
- Anyone with the link can edit or delete everything. Use **Export data** regularly for a backup; **Import data** restores it.
- The directory is public. Do not store private information in it.
- The Firebase `apiKey` is not a secret; the rules protect the data. For extra protection, restrict the key to your `github.io` address in Google Cloud Console > APIs & Services > Credentials.
- To limit editing to certain people later, switch to Email/Password sign-in and tighten the `.write` rule.
