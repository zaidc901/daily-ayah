# Daily Ayah privacy

Daily Ayah is designed to work locally and privately. It does not operate a developer-owned server or sell user data.

- The optional display name is user-provided interface data. It is stored with the user's other preferences through Chrome's `chrome.storage.sync`; Daily Ayah's developer does not receive or access it.
- It sends no analytics or telemetry.
- It does not track browsing activity.
- It stores only interface preferences through Chrome’s `chrome.storage.sync` API.
- It makes no verse-data API calls; verse content is bundled in `data/verses.json`.
- It has no accounts, cookies, advertisements, or backend.
- The optional search field sends a query only when the user submits it, through Chrome’s default search provider. Daily Ayah does not store the query or receive the provider's search results.
- Voice search is opt-in and only starts when the user presses the microphone button. It uses Chrome’s Web Speech API when available; speech processing and any related network handling are controlled by Chrome’s speech implementation.
- Greeting and date formatting use the timezone configured by the browser/operating system through `Intl.DateTimeFormat`; the extension does not request location access or infer a country.
- External Quran.com, Tanzil, and other source links load only when the user intentionally opens them.

Users can remove the saved display name and other preferences from the extension's Settings, Chrome's extension storage controls, or by uninstalling the extension. Daily Ayah retains no separate copy of this information.

The extension requests only `storage` for preference persistence and `search` for the optional Chrome search integration.
