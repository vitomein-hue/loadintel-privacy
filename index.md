# Load Intel Privacy Policy

Effective date: December 22, 2026

Load Intel is an offline-first reloading logbook. It has no Load Intel account,
advertising, analytics, tracking SDK, or developer-operated backend. Core app
features work without location permission and without an internet connection.

## Information stored on your device

Load Intel stores the information you enter in a local SQLite database on your
device. This can include firearms, component inventory, load recipes, range
results, chronograph values, group measurements, notes, safety flags, and
returned weather observations. App settings, supporter badge state, and a
boolean marker used to recover an unfinished store transaction are also stored
locally.

Target photos are copied to app storage and may also be saved to the device's
photo library or gallery. The database stores paths that reference those
photos. Load Intel does not upload these records or photos to a Load Intel
server because no such server exists.

## Optional weather lookup and location sharing

Weather lookup is optional and is initiated only when you select **Retrieve
Weather** during a range test.

- If you select **Use My Location**, the operating system asks for location
  permission when needed. Load Intel obtains the device's current or last-known
  coordinates and sends those coordinates over HTTPS to the U.S. National
  Weather Service at `api.weather.gov` to find a nearby observation.
- If you enter a U.S. ZIP code, Load Intel sends that ZIP code over HTTPS to
  Zippopotam.us. If that lookup does not succeed, Load Intel sends the ZIP code
  to the OpenStreetMap Nominatim service. The resulting coordinates are then
  sent to `api.weather.gov`.

Those external services necessarily receive request metadata such as the
requester's IP address and may process or retain requests under their own
policies. Load Intel does not send a name, Load Intel account identifier, or
advertising identifier with weather requests. The app saves the weather values
returned by the service with the range record; it does not save the raw GPS
coordinates or entered ZIP code in its database.

If permission is denied, location services are disabled, or a weather service
or internet connection is unavailable, the lookup stops gracefully. Recipes,
range tests, calculations, history, inventory, photos, backup, and export remain
available.

Relevant third-party information:

- National Weather Service API: https://www.weather.gov/documentation/services-web-api
- National Weather Service privacy policy: https://www.weather.gov/privacy
- OpenStreetMap Foundation privacy policy: https://osmfoundation.org/wiki/Privacy_Policy
- Nominatim usage policy: https://operations.osmfoundation.org/policies/nominatim/
- Zippopotam.us: https://www.zippopotam.us/

## Optional supporter purchases

Load Intel is completely free. Bronze, Silver, and Gold supporter badges are
optional, one-time, cosmetic non-consumable purchases. They do not unlock or
restrict any function.

Purchases are processed by Apple App Store or Google Play through their billing
services. Load Intel receives store transaction status, the selected supporter
product identifier, and store verification data needed to record and
acknowledge the purchase. The app stores the highest owned badge locally and
suppresses future supporter reminders. Load Intel does not receive or store
your payment-card or bank-account details.

The applicable store processes purchase and account information under its own
privacy terms:

- Apple privacy policy: https://www.apple.com/legal/privacy/
- Google privacy policy: https://policies.google.com/privacy

## Backup, restore, export, and sharing

You can create a manual JSON backup containing local app records and settings.
The backup contains stored target-photo references but not the target-photo
files themselves. Import replaces the applicable local records after an
on-screen warning while preserving installation-specific supporter state.

You can also export or share tested-load information in supported formats. A
backup or export remains local until you choose a destination or invoke the
system share interface. Once you send a file to another app, cloud drive,
message recipient, or storage provider, that destination's privacy practices
apply. Load Intel does not automatically upload or synchronize backups.

## Permissions

- **Location:** requested only after you choose location-based weather lookup.
- **Camera and photo library/gallery:** used to capture, select, and save target
  photos.
- **Internet:** used for optional weather lookup, optional supporter store
  purchases or restoration, and opening legal-policy links at your request.

You can deny optional permissions and continue using the core app.

## Analytics, advertising, and tracking

Load Intel contains no analytics, advertising, cross-app tracking, or data
broker integration. Merriweather font files are bundled with the app and are
not downloaded at runtime.

## Retention and deletion

Local records remain until you delete them, replace them through backup import,
clear the app's data, or uninstall the app. Files you exported or shared must
be deleted from their destination separately. External weather and store
providers control their own request and transaction retention.

## Children

Load Intel is a technical firearms and ammunition-reloading recordkeeping tool
and is not directed to children. It does not knowingly collect children's
personal information through a developer-operated service.

## Policy changes and contact

This policy should be updated when Load Intel's data practices change. Privacy
questions can be sent through the developer contact shown on Load Intel's App
Store or Google Play listing.
