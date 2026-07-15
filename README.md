# .../stats-city/

> This repository serves as a lightweight, automated redirection gateway for the main **[GitHubStatsCity](https://github.com/albertolicea00/GitHubStatsCity)** project.

[![Build & Deploy](https://github.com/albertolicea00/GitHubStatsCity/actions/workflows/deploy.yml/badge.svg)](https://github.com/albertolicea00/GitHubStatsCity/actions/workflows/deploy.yml)
[![Redirects to](https://img.shields.io/badge/Redirects%20to-GitHubStatsCity-success?style=flat&logo=github)](https://github.com/albertolicea00/GitHubStatsCity)
[![Redirect Bridge](https://img.shields.io/badge/Redirect%20Bridge-static-orange?style=flat&logo=html5)](https://github.com/albertolicea00/GitHubStatsCity)



Its primary purpose is to provide a cleaner, shorter, and more user-friendly URL (`stats-city`) for easy sharing and a more aesthetic presentation.

---

## 🗺️ Redirection Target

*   **Source URL**: `https://albertolicea00.github.io/stats-city/`
*   **Destination URL**: `https://albertolicea00.github.io/GitHubStatsCity/`

---

## 🛠️ How it Works

The redirection is performed using two fail-safe mechanisms inside `index.html`:

1.  **JavaScript Redirect** (Instant):
    ```javascript
    window.location.href = "https://albertolicea00.github.io/GitHubStatsCity/";
    ```
2.  **HTML Meta Refresh** (Fallback):
    ```html
    <meta http-equiv="refresh" content="0; url=https://albertolicea00.github.io/GitHubStatsCity/">
    ```

It features a stylized dark-themed loading screen to ensure a seamless visual transition.

---

## 🏙️ Main Repository

For the full codebase (frontend client, Cloudflare Worker backend, 3D assets, and specifications), visit the parent project:

👉 **[albertolicea00/GitHubStatsCity](https://github.com/albertolicea00/GitHubStatsCity)**
