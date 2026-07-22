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
- Prayer times are off by default. If enabled, Chrome asks for location access and approximate coordinates are sent over HTTPS to AlAdhan’s prayer-time API to calculate that day’s times. Daily Ayah does not store the coordinates or operate that service.
- Weather is off by default. If enabled, the same in-memory location is sent over HTTPS to Open-Meteo to retrieve the current temperature and condition code. Daily Ayah does not store the coordinates or operate that service.
- Greeting and date formatting use the timezone configured by the browser/operating system through `Intl.DateTimeFormat`; location is requested only for the optional prayer-times or weather feature.
- External Quran.com, Tanzil, and other source links load only when the user intentionally opens them.

## Chrome Web Store Limited Use statement

Daily Ayah uses information only to provide its single purpose and its clearly disclosed, user-facing options. The optional display name is used only for the greeting. Approximate location is used only to provide the user-requested prayer-time and weather displays. A submitted search query is passed to the user's chosen default search provider only when the user intentionally searches. Daily Ayah does not sell, advertise against, profile, or use this information for personalized advertising; does not build browsing histories; and does not permit human access to user data. Daily Ayah does not operate a developer-owned server or retain a separate copy of this information.

Users can remove the saved display name and other preferences from the extension's Settings, Chrome's extension storage controls, or by uninstalling the extension. Daily Ayah retains no separate copy of this information.

The extension requests `storage` for preference persistence, `search` for the optional Chrome search integration, and `geolocation` for optional location-based features. The AlAdhan host permission is optional and requested only when prayer times are enabled. The Open-Meteo host permission is declared for the optional weather display, but no weather request is made unless the user enables weather and location access is available. Open-Meteo’s free API is intended for non-commercial use and requires attribution; the interface links to Open-Meteo when weather is displayed.
