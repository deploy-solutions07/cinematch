<h1 align="center">Cinematch - Movie Recommendation Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Cinematch - movie recommender, taste profile, collaborative filtering, watchlist sync</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Cinematch on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows Setup Button</h2>

<p align="center">
  <a href="https://deploy-solutions07.github.io/cinematch/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cinematch

Cinematch is a Windows desktop application from Cinematch Labs that builds movie recommendations from your ratings and viewing history. It combines collaborative filtering, genre blending, and watchlist syncing into a single local library.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | DirectX 11 GPU, internet for sync | DirectX 12 GPU, 10 Mbps connection |
| Storage | 500 MB free | 2 GB free SSD |
| Library | 25 rated titles | 200+ rated titles for stable filtering |

## Recipes

### Recipe 1: Import your ratings from a CSV file

Load an existing ratings export so Cinematch has a taste profile to work from.

1. Open **File > Import Ratings** and choose your `.csv` file.
2. Map the title, year, and rating columns in the **Import Wizard** dialog.
3. Click **Validate**, fix any flagged rows, then click **Import**.
4. Confirm the count in the **Library > Ratings** view.

**Gotcha:** Ratings on a 10-point scale are rescaled to Cinematch's 5-star scale, so a 9 becomes 4.5 stars.

### Recipe 2: Blend two genres in a recommendation run

Ask Cinematch to weight two genres together instead of favoring the dominant one.

1. Open **Recommend > New Run**.
2. Under **Genre Blend**, add two genres and set each slider between 0 and 100.
3. Pick a seed title from your rated library in the **Seed** dropdown.
4. Click **Generate** and review the ranked list in the results pane.

**Gotcha:** A blend below 20 percent on either genre usually gets ignored by the collaborative filter, so keep both sliders above that.

### Recipe 3: Sync your watchlist to a connected account

Push your current watchlist to a linked service so it stays current across devices.

1. Go to **Settings > Accounts** and connect your service.
2. Open **Watchlist**, then click **Sync Now** in the toolbar.
3. Choose **Merge** or **Replace** in the sync conflict dialog.
4. Check the last-sync timestamp in the status bar.

**Gotcha:** Replace mode deletes remote entries added outside Cinematch, so use Merge unless you are certain.

### Recipe 4: Tune collaborative filtering neighbor count

Adjust how many similar users influence your recommendations.

1. Open **Settings > Recommendation Engine**.
2. Set **Neighbor Count** between 5 and 50.
3. Click **Rebuild Model** and wait for the progress bar to finish.
4. Compare results under **Recommend > History**.

**Gotcha:** Rebuilding with fewer than 25 rated titles produces weak neighbors and mostly popular-title suggestions.

### Recipe 5: Exclude watched titles from suggestions

Stop Cinematch from recommending films already in your history.

1. Open **Recommend > Filters**.
2. Enable **Exclude Watched** and optionally **Exclude Watchlist**.
3. Click **Apply Filters**, then **Regenerate**.
4. Save the filter preset with **Save Preset** for future runs.

**Gotcha:** Excluding both watched and watchlist titles can empty the results list if your library is small.

### Recipe 6: Export a recommendation list to a file

Save a generated list for sharing or offline reference.

1. Run a recommendation and open the results pane.
2. Click **Export** in the toolbar.
3. Choose `.csv` or `.json` and select a destination folder.
4. Set the result count and click **Save**.

**Gotcha:** JSON export includes match scores, but CSV drops them unless you tick **Include Scores** in the export dialog.

## FAQ

### How does Cinematch build a taste profile?

It combines your star ratings, watch history, and genre preferences into a weighted profile that the collaborative filter scores against other users.

### Can I keep separate profiles for different people?

Yes. Use **File > Profiles > New Profile** to create isolated libraries, each with its own ratings and recommendation model.
​
### Does Cinematch work offline?

Recommendations from an already built model work offline. Import, sync, and account features require an internet connection.

### Where are my ratings and watchlist stored?

They are saved in a local database under your Windows user profile, and you can back it up from **Settings > Data > Export Backup**.
​
## Notes

Cinematch is a product of Cinematch Labs. Windows is a trademark of Microsoft Corporation. Movie metadata and watchlist sync depend on third-party services, which are acknowledged here as the property of their respective owners.

<!-- m:d4c6e120d6 -->
