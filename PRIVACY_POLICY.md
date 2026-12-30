# Privacy Policy for ZNeko Launcher

**Last updated on December 30, 2026**

ZNeko Launcher is a local-first Android frontend. It does not include advertising or analytics SDKs, and the ZNeko developers do not operate an account system that collects your personal information.

## Information processed on your device

ZNeko uses files, launcher data and information about installed apps to organize your library.

- Files and folders you explicitly select through Android's Storage Access Framework, including file names and other metadata needed to organize your game library.
- Artwork, metadata, audio, settings, and other launcher data you add or generate.
- The list of apps you can launch, used to show apps and assign compatible emulators to game folders. ZNeko keeps this list on your device. If you scrape artwork for an Android app in your library, ZNeko may send that app's title or the search name you set to iiDB or SteamGridDB, depending on which services you enable.

When you launch a game, ZNeko gives the selected file's Android URI to the emulator you assigned. That emulator is a separate application with its own privacy practices.

## Online services

Scraping and account services are optional. During initial setup, ZNeko automatically tries to download a folder icon pack if you are online. You can use the launcher offline. ZNeko connects directly to the following services over HTTPS.

- **NeoAssets** provides folder icon packs. ZNeko stores pack metadata, discovery history and downloaded icons on your device so you can use the icons offline. Each pack download increases its public download count. NeoAssets receives standard connection information, including your IP address.
- **iiDB** receives your API key and requests for artwork, screenshots and soundbites. Depending on your search, ZNeko sends game titles, arcade identifiers, collection names or IDs for games, platforms and collections. Requests may also specify media types and your preferred region. ZNeko can group up to 25 lookups in one request. It sends the key only to iiDB's authenticated developer API and downloads media without the key.
- **ScreenScraper** receives your username and password. To find a game, ZNeko sends the platform ID and either a game ID, a file name or a search term such as the game title. The game ID may come from an earlier match or your RomM server. ZNeko requests metadata, artwork, screenshots and video previews from ScreenScraper and may download media from its mirrors.
- **SteamGridDB** receives your API key, search terms, game IDs and artwork requests. When you open the Assets Catalog, ZNeko requests icons and grids for all supported platforms at most once a week unless you refresh the catalog. It downloads images for packs you browse or install. ZNeko saves the catalog in your data folder, including the SteamGridDB usernames and profile IDs of the people who uploaded the artwork.
- **RetroAchievements** receives your username, API key, game IDs and console IDs to display your achievements.
- **KLIPY** receives requests directly from your device over HTTPS when you browse or search GIFs or stickers in the Home artwork picker. ZNeko sends your search query, language preference, a random anonymous client identifier stored on your device, and which item you select (to register the pick). Previews load directly from KLIPY's servers; only the item you choose is downloaded to your local data folder for offline Home display.

To avoid repeated searches, ZNeko can save search terms, matched game IDs, artwork selections and records of unsuccessful lookups in your local game metadata. If iiDB, ScreenScraper or SteamGridDB finds no match or has no media for a game, ZNeko may skip the same lookup for up to seven days. The records can remain in your data folder after that period.

ZNeko can download public data and media from sources such as GitHub, including 3D models and a community dataset of HowLongToBeat completion times. ZNeko matches games against that dataset on your device.

The manual web picker can open sites such as iiDB, Google Images and SteamGridDB. These sites may receive your search terms, IP address, browser information and first-party cookies. ZNeko does not add advertising trackers and blocks third-party cookies in the web picker.

Each external service handles information under its own privacy policy. ZNeko does not control their retention or use of information.

## Local network access

On supported Android versions, ZNeko may request the **Nearby devices** permission to find a ZNeko Link companion or connect to Link, S3 or RomM on your local network. During discovery, ZNeko checks local Wi-Fi addresses for the Link service. You can also enter a companion's address manually. Devices contacted can see your local IP address. You can revoke this permission in Android's app settings.

## ZNeko Link

ZNeko Link lets you pair with a companion device and transfer selected files over your local network. During first pairing, the devices establish an encrypted TLS connection and display a verification code. Approve the request in ZNeko Link only after checking that the same code appears on both screens, then confirm the match in the launcher. The launcher remembers ZNeko Link's certificate so later connections can reject an unexpected device.

During automatic discovery, ZNeko checks whether the Link port is open and uses HTTPS to identify the service. Pairing, authenticated requests and file transfers travel over encrypted connections directly between the devices. ZNeko stores the paired device name, certificate fingerprint and a randomly generated access credential locally so it can recognize and authenticate the companion.

If you choose to receive service credentials from ZNeko Link (such as iiDB, ScreenScraper, SteamGridDB, RetroAchievements, or your S3 storage connection string), the transfer is initiated only on your request and requires explicit confirmation in ZNeko Link on your companion device. Credentials travel directly over the encrypted local TLS connection, are saved in ZNeko's encrypted app-private storage on your device, and are never sent to or routed through ZNeko servers.

If you include the launcher configuration in a backup, ZNeko includes your settings and excludes your saved service credentials. ZNeko Link encrypts the transfer. The backup remains in the destination folder you selected. Only transfer configuration backups to a device you trust.

## S3-compatible cloud storage

ZNeko can connect to an S3-compatible storage service that you provide, such as Amazon S3, Backblaze B2, Cloudflare R2, Wasabi, or a server you run yourself. The bucket is yours. The ZNeko developers do not operate it, cannot read it, and are not a party to your agreement with the provider.

You supply the endpoint, region, bucket name, access key ID, and secret access key. These are saved locally with your other service credentials and are never sent to the ZNeko developers; they are used only to sign requests to the endpoint you entered. Treat them as more sensitive than the other keys ZNeko stores. Depending on how you scoped them, they may grant full read and write access to the bucket.

When you use this feature, ZNeko sends the following directly to your provider over HTTPS:

- **Game files you choose to upload,** stored under `roms/` with their platform folder and file name.
- **Folder backups you create,** stored under `backups/` as one archive of the folder's contents, alongside a small file recording that archive's size, its number of files, when it was written, and a fingerprint of the folder's shape. The fingerprint is derived from file paths, sizes, and modification times, never from file contents.
- **Requests to list, download, rename, and delete** those objects.

To move a whole file, ZNeko generates a pre-signed URL that authorizes one request for a limited time and hands that URL to the component performing the transfer, so the secret key stays inside the launcher's signing code.

ZNeko keeps a local list of the game objects in your bucket so your library can be shown without contacting the provider every time. It holds object names and sizes only, and it is discarded when you disconnect the account.

Deleting a game or a backup from ZNeko removes the object permanently. On a bucket with versioning enabled it removes every stored version of that object along with its delete markers, rather than hiding the current version behind a marker, so the space is actually reclaimed. ZNeko also removes superseded versions when it uploads and when it refreshes the backup list. Your provider may still hold data beyond ZNeko's reach under your agreement with it, such as its own replication or backups, or a minimum retention period applied by your plan.

## RomM server

ZNeko can connect to a self-hosted RomM server (version 5.4 or newer) that you operate or have access to. The server is yours or your host's; the ZNeko developers do not operate it, cannot read its contents, and are not a party to your hosting agreement.

To connect, enter your RomM server address. ZNeko asks RomM for a short code that you approve in a browser. The request includes a random identifier ZNeko creates for this device, its Android device name (or manufacturer and model if unnamed), the ZNeko version and the platform (Android). RomM uses these details to identify the device in your account.

ZNeko requests read and write permissions for your profile, library, game data, media, devices, firmware, collections and playlists. Once you approve pairing, RomM issues a token for the permissions it grants to this device. ZNeko stores the token and server address locally with your other service credentials. You never enter your RomM account password in ZNeko.

For HTTPS connections, you can import a client certificate and private key for mutual TLS (mTLS). You can also import custom certificate authority (CA) certificates to verify the server. The server can receive your client certificate, including any identifying details it contains. ZNeko keeps the imported private key in Android Keystore and uses the certificate file's passphrase only during import. ZNeko saves custom CA certificates, imported file names and the configured server host in app-private storage.

Disconnecting leaves imported certificates on the device. To remove them, go to **Settings > Link, S3 & RomM > Certificates**. Removing a client certificate also removes its imported private key. The original files you selected remain in their folders.

ZNeko connects directly to the server at the address you enter. HTTPS encrypts the connection. With HTTP, others on the network may be able to read your token and the data you transfer.

ZNeko uses your RomM connection to manage your library and saves.

- Retrieve your games and platforms. To display the library without contacting the server on every launch, ZNeko caches file paths, game and file IDs, sizes and whether each file is extra content. Disconnecting clears this list.
- Download games you choose to transfer to your device.
- Retrieve game metadata, artwork, screenshots, and video previews from your RomM server for matching games in your local library when scraping with RomM enabled as a source.
- List, export, and import game save files and folders between your device and RomM when using RomM Saves.

Disconnecting removes the token from this device. To revoke the token on the server, use RomM's device settings.

## Home web widgets

Home web widgets are optional tiles you configure yourself. They remain empty until you enter an HTTP or HTTPS web address or choose a local HTML file from your device. The ZNeko developers do not curate, operate, host, or endorse any third-party sites or widget files you load.

- **Web URLs:** Requests travel directly from your device's Android WebView to the address you entered. Third-party sites receive your IP address and standard HTTP request data and handle data according to their own privacy policies and terms.
- **Local HTML files:** Selected HTML files are copied into ZNeko's app-private storage and loaded inside an isolated local widget origin separate from the launcher's own interface, using standard WebView storage such as `localStorage` or `IndexedDB` solely on your device.
- **Sandboxing and permissions:** Widget views disable third-party cookies, mixed insecure content, geolocation, camera, microphone, popup windows, and arbitrary device file access. Web widgets do not have a scripting bridge to ZNeko's private credentials, ROM folders, or launcher storage.

You can remove any web widget or replace its HTML file from the Home editor. Deleting a local HTML widget or clearing ZNeko's storage in Android's **App info > Storage and cache > Clear storage** removes its stored HTML copy and WebView site data from your device.

## Optional diagnostic logs

Logging is off by default. If you turn on **Logs**, ZNeko keeps a local report of up to 64 KiB to help diagnose problems. It includes app, Android and WebView versions, the device manufacturer and model, timestamps, a temporary session ID, app activity, memory and power events, standby transitions, display and window details, error types, sanitized stack locations and the identifier of the emulator integration you launched.

To troubleshoot library scans, connections and scraping, the report may include file and folder counts, the services used, lookup methods, media types, request durations, HTTP status codes, download and save results, and categories of errors. Certificate import entries may include the key algorithm, certificate count and import errors. Scraping entries use counts and labels, such as whether a file name needed correction. They omit game titles, file names, search terms, game IDs and request URLs.

To investigate unexpected shutdowns, the report may also include process names and IDs (PIDs), Android system UIDs, process exit reasons and times, and sanitized system exit descriptions, including resource usage details such as CPU time. PIDs and UIDs are identifiers assigned by Android to processes and apps on your device.

ZNeko excludes ROM contents, account credentials and unique device identifiers from diagnostic logs. It shortens exception messages and redacts storage paths and URIs, web addresses, host names and IP addresses. Some messages may still contain names related to an error.

ZNeko keeps the report in app-private storage and saves a copy as `diagnostic-log.txt` in your selected assets folder. Turning off **Logs** stops recording and leaves the existing report in place. You can delete the exported copy from that folder. ZNeko never sends logs automatically. You can review the file and choose whether to share it with the ZNeko developers.

## Storage, backup, and deletion

ZNeko stores account credentials, including S3 keys and RomM device tokens, in app-private storage. It encrypts them with AES-256-GCM using a key created and kept in Android Keystore. ZNeko excludes these credentials from the data folder you select and from launcher backups. It never sends them to the ZNeko developers. The RomM section above explains how ZNeko stores imported certificates and private keys.

ZNeko disables Android cloud backup for its app-private data and asks Android to exclude that data from supported device-to-device migration. Android notes that some device manufacturers may still migrate app data directly between devices despite an app's backup setting. Any such migration is performed by the operating system; the ZNeko developers cannot access it.

You can remove app-private data through Android's **App info > Storage and cache > Clear storage** option. Clearing storage or uninstalling ZNeko erases your saved service credentials. Files stored in a folder you selected, including artwork, backups, and diagnostic reports, may remain after clearing storage or uninstalling ZNeko and must be deleted from that folder separately. External services retain information according to their own policies.

## Children's privacy

ZNeko Launcher is not directed to children under 13, and the ZNeko developers do not knowingly collect personal information from children.

## Changes to this policy

This policy may be updated when ZNeko's features or data handling change. The date at the top will identify the latest version.

## Contact

For privacy questions, contact the ZNeko project through its official repository:

- [https://github.com/zneko-org/zneko-launcher](https://github.com/zneko-org/zneko-launcher)
