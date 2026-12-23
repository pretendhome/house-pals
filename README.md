# House Pals: set-up for Claude

Everything for setting up House Pals in Claude, in one place.

## Get the files on this computer (no Git needed)
Download: https://github.com/pretendhome/house-pals/archive/refs/heads/main.zip
Unzip it, then open `0_START_HERE.txt`.

## Before you start
- Claude Code needs a paid Claude plan (Pro or Max). Check: claude.ai → Settings → Billing.
- On Windows, Claude Code needs Git for Windows. In PowerShell: `winget install --id Git.Git -e`
  (or download from https://git-scm.com/download/win), then close and reopen PowerShell.

## Claude Code on Windows (PowerShell)
    irm https://claude.ai/install.ps1 | iex
    cd $HOME\Downloads\house-pals-main
    claude
Sign in with the Claude account in the browser when it asks. Start `claude` inside this folder:
it reads `CLAUDE.md` and already knows House Pals, her prices and her rules.
If `claude` is not found after installing, close and reopen PowerShell.
On a Mac or Linux: `curl -fsSL https://claude.ai/install.sh | bash`

With Git installed: `git clone https://github.com/pretendhome/house-pals.git`

## What is here
- `CLAUDE.md`: what Claude Code reads first in this folder (the business, the rules, the files)
- `0_START_HERE.txt`: setting up the House Pals project in Claude (5 minutes)
- `PROJECT_INSTRUCTIONS.txt`: paste once into the project instructions
- `MY_PROMPTS.md`: the everyday prompts (website, Today board, Stripe, bookings, plan, billing, posts)
- `SPECS.md`: the set-up specs (Housecall Pro check, safety and history, booking settings, connectors, WordPress, website, Today board)
- `TODAY_BOARD.html`: the one-page Today board
- `website/`: the two home page designs (green, pink), the logo and photos
- `HOUSE_PALS_FOR_CLAUDE.zip`: the same files in one zip

## Remote help later
Chrome Remote Desktop: https://remotedesktop.google.com/access (install, set a PIN; turn it off any time).
