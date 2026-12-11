# AniWorld App Links

This repository serves the static GitHub Pages site for short AniWorld series links.

- Pages URL: https://aniworldreleases.github.io/
- Android App Links statement: https://aniworldreleases.github.io/.well-known/assetlinks.json
- Shared series URLs: https://aniworldreleases.github.io/s/<series-slug>

The `404.html` page accepts only safe series slugs and forwards visitors without the app to `https://aniworld.to/anime/<series-slug>`. Android users with the app installed should open the shared link in the app after the App Links association has been verified.

The app package is `de.aniworld.app`. The asset statement contains the SHA-256 signing certificate fingerprint used by its current Dev and Live builds.
