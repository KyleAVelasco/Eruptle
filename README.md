# Eruptle

**Spell your way out. The lava is coming.**

Eruptle is a pixel-art word game set inside a volcano. Each round gives you a category. Every letter of your answer stacks a block under your character, and the lava rises after every round. Stack enough letters to climb out the top before you get cooked.

Play it at **https://eruptle.com**.

## Modes

- **Daily (Normal and Hard):** 7 prompts, the same for everyone that day. Each day has its own letter target, shown before you play. Reach it to escape early for bonus points.
- **Endless:** one run. The lava never stops rising and keeps speeding up, and every answer brings a new prompt.
- **Unlimited:** endless rounds with faster lava each round.
- **Multiplayer:** practice against bots. When the game runs on Claude, there are also live rooms with join codes and matchmaking with random players (see below).
- **Tutorial:** a guided 3-round game that starts on your first play.

There are also 8 characters and 8 outfits to unlock. Each unlock costs about twice as much as the one before it. The game also has achievements, XP tiers from Pebble to Inferno, share cards, chiptune music and sound effects.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: HTML, CSS and JavaScript in one file. It has no build step and no dependencies, apart from two Google Fonts. |
| `CNAME` | Tells GitHub Pages to serve the site at `eruptle.com`. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
| `preview.png` | The picture shown when someone shares a link to the site. |
| `favicon.png` | The browser tab icon. |

To play locally, open `index.html` in a browser.

## Hosting on GitHub Pages with eruptle.com

1. **Create the repo.** On github.com, click **New repository** and name it, for example, `eruptle`. Make it **Public**, because free GitHub Pages needs a public repo. Don't add a README, because this folder already has one.
2. **Upload the files.** In the new repo, click **uploading an existing file**. Drag in every file from this folder: `index.html`, `README.md`, `CNAME`, `.nojekyll`, `preview.png` and `favicon.png`. Then click **Commit changes**.
   - On a Mac, Finder hides `.nojekyll`. Press **Cmd + Shift + .** in the folder to show it. The site still works without it.
3. **Turn on Pages.** Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the **main** branch and the **/ (root)** folder, then click **Save**.
4. **Set the domain.** On the same page, type `eruptle.com` under **Custom domain** and click **Save**. The `CNAME` file already says this, so GitHub should fill it in for you.
5. **Point eruptle.com at GitHub.** Sign in where you bought the domain, then open its **DNS** settings. Delete any default "parking" A or CNAME records first, then add these:

   | Type | Host / Name | Value |
   | --- | --- | --- |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |
   | CNAME | `www` | `YOUR-GITHUB-USERNAME.github.io` |

   For the CNAME, use your own GitHub username and leave out the repo name.
6. **Wait, then turn on HTTPS.** DNS changes can take anywhere from a few minutes to 24 hours. When **Settings → Pages** shows that your DNS check passed, tick **Enforce HTTPS**.
7. **Optional: verify the domain** under your GitHub profile's **Settings → Pages → Add a domain**. This stops anyone else's repo from claiming eruptle.com.

To update the game later, upload a new `index.html` to the repo. The site refreshes within a minute or two.

Source: GitHub Docs, ["Managing a custom domain for your GitHub Pages site"](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## What works on eruptle.com today

These work fully on the standalone site: Daily, Endless, Unlimited, VS Bots, the tutorial, characters, achievements, sharing, music and sound. Progress is saved in each player's browser.

Some online features currently run on Claude's artifact platform, and a plain GitHub Pages site has no server behind it. On eruptle.com:

- **Leaderboards:** the Ranks screen shows your tier and stats, but there's no shared leaderboard yet.
- **Live rooms and random matchmaking:** these say they aren't available yet.
- **AI answer judge:** answers are checked against the built-in lists of about 3,300 answers. Unusual answers that aren't on a list won't be accepted.

To turn these on for everyone, the site needs a small backend, such as Supabase or Firebase (both have free tiers), for scores and real-time rooms. The game's code already keeps these features separate, so they can be switched to a backend without changing gameplay.
