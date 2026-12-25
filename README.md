# Sports & Live Events (`community.live-events`)

A hosted TypeScript Live TV source plugin for Ether that turns M3U playlists and Xtream Codes IPTV logins into unified live sports and PPV event channels with multi-source failover, user-chosen categories, and optional ESPN/Tickarr schedule enrichment.

## Features

- **Multi-source M3U & Xtream failover/combine:** pool duplicate streams across providers onto one channel, or fall back to the first working source.
- **Encrypted backup Xtream slot:** primary (`xtreamPassword`) and backup (`backupXtreamPassword`) Xtream credentials are stored encrypted in Ether's secret store. Legacy pipe-delimited `backupXtreamServers` entries remain supported for backward compatibility (unencrypted).
- **Event windowing & filtering:** keeps only live/PPV events within your before/after hour window while filtering empty slots, placeholders, rebroadcasts, and optional adult groups.
- **Coexists cleanly with `org.ether.sports`:** `publishLiveEvents` defaults to `true` (powered by Tickarr-first caching on its own `events` feed) and can be toggled off if you only want Live TV channels.
- **Stable channel IDs & EPG enrichment:** channel IDs stay tied to the canonical event (not `streams[0].url`), keeping favorites, locks, and guide data stable when stream quality/priority changes.
- **Tickarr-first scheduling with ESPN fallback:** uses Tickarr's single schedule endpoint first (covering 70+ leagues and 3,900+ events), querying ESPN only for the 7 token-only leagues (`f1`, `nascar`, `indycar`, `atp`, `wta`, `pga`, `ufc`) plus full Division I `ncaam`/`ncaaw` (`groups=50`) supplementation when Tickarr succeeds. Automatically falls back to all 25 ESPN scoreboards if Tickarr is unavailable, with stale-cache fallback during transient outages.
- **Broadcast networks & stale-slot suppression:** appends broadcast network names to Live now card details (`status.detail`) and tracks undated or dateless solo-time placeholders so dead provider slots stop resurrecting across refreshes.

## Key Settings

- **Playlist & Xtream sources:** `m3uUrl`, `m3uPriority`, `xtreamServer`, `xtreamUsername`, `xtreamPassword` (secret), `xtreamOutput`, `xtreamPriority`.
- **Backup sources (advanced):** `sourceStrategy` (`combine` | `failover`), sealed backup Xtream slot (`backupXtreamServer`, `backupXtreamUsername`, `backupXtreamPassword`, `backupXtreamOutput`, `backupXtreamPriority`), extra `m3uUrls`, legacy `backupXtreamServers`, and `categoryMappings` (`Source => Target`, case preserved).
- **Channel groups:** `selectedGroups` (supports `*` wildcards), `autoIncludeNewGroups`, `hideAdultGroups`.
- **Lineup & guide:** `startChannel`, `groupMode`, `filterMode`, `eventLeadHours`, `eventAfterHours`, `tickarrMode`, `marketScope`, `eventDedupeMode`, `publishLiveEvents`, `televisedOnly`.

## Development, Testing & Packing

```sh
# Offline unit tests (Node 24+)
node --test tests/plugin.test.ts

# Conformance check & copy lint via Ether
ether plugin check .

# Pack verified archive
ether plugin pack -o dist/community.live-events-0.11.0-dev.1.etherpkg .
```

## Notes

- `contributes.channels.refresh` is `"1h"` to match Ether's Live TV adapter minimum refresh cadence.
- Only `site.api.espn.com`, `a.espncdn.com`, `api.tickarr.com`, and operator-approved hosts are declared in `permissions.network`.
- Dynamic IPTV/Xtream redirect CDNs can be allowlisted per source in Ether's **Live TV → Sources → Playback CDN domains** (for example, `*.your-cdn.example`) rather than in plugin code.
- `/ether/view/overview` reads only from in-memory or KV cache to stay well inside Ether's 2-second view budget; cold caches display a warming notice until the next refresh completes.
