# LingoTube public content catalog

Validated creator-hosted video metadata already displayed on https://lingotube.app/shadowing. No application source, credentials, transcripts, or downloaded audio/video are stored here.

The private LingoTube updater checks the fixed radar source daily, verifies real embedding/playback, keeps original attribution, and admits at most three new videos per Shanghai day. Existing entries are immutable. A failed check retains the last published catalog.

Only the dedicated updater deploy key can publish routine updates. Catalog changes are atomic Git commits. `health.json` records the latest successful check separately from actual additions.
