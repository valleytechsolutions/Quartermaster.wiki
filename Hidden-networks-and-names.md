# Hidden networks and remembered names


A hidden network has not supplied a usable name in that observation. Quartermaster can still identify its access point by its BSSID, the Wi-Fi address. **Hidden 01:23:45**, for example, uses the last three pairs of that address so unnamed entries are easier to tell apart. This suffix is a short display aid, not a unique identity; tracking always uses the full address. Band, channel, security and signal remain available. Small DIY screens show the details that fit their layout.

When Quartermaster hears a name for the same access point during a drive, it updates the existing entry. A later blank reading does not erase that name or create another unique network just because the name changed. Recon now retains names heard within its session in the same way. Actual newly received names replace older ones.

**Previously: Example name** means the local history remembers that name for the exact access point, but the current entry has not confirmed it. The hint can come from an earlier drive, another mode or an entry released from memory during a long session. Recon's device details show **Previously seen as** and explain that distinction alongside the full address and radio details. An access point can be renamed, replaced or imitate another address, so a remembered name is a hint rather than proof of its present name or owner. Manufacturer evidence, where Recon already provides it, is separate from the network name.

Historical hints are for the screen. They do not fill the current recording's SSID, alter unique-network counts or supply evidence to alert classifications. Names actually heard during the current drive still follow the existing saved-log behavior. Quartermaster cannot discover a never-observed name from the address alone.

To inspect an unnamed device in Recon on CardputerZero, press **A** to show all devices, select its row and press **OK**. On a DIY screen, hold **K3**, choose **All**, then open the device. The detail view can be scrolled to read the full address and radio information.

Name history works with **Monitor mode Off**. It uses observations already delivered by the existing scanners and nodes; it adds no connection attempt, scan request or channel change. The cache learns from this version onward and does not scan old recording files. See [Files and logs](Logs-and-uploads#remembered-wi-fi-names) for storage, retention and removal.


## Local name history and privacy


`wifi-names.json` keeps up to 20,000 names for exact access-point addresses. A name stops being offered as a hint after 90 days without another named observation. Expired entries are removed when the cache is loaded and rewritten; this is not a scheduled deletion while the app is closed. An entry contains the address, the name and when that name was heard; it contains no GPS coordinates, passwords or upload keys. On Linux the file is created with owner-only permissions. It is not included in uploads or phone log downloads.

The screen marks an unconfirmed historical name as **Previously:**. Only an actual named observation refreshes the history; repeated hidden sightings do not prove the old name is still in use. Names learned by Wardrive and Recon share this cache. Ignored or filtered Wardrive observations do not add entries. Existing recording files are not read to populate it.

File loading and saving run on a background worker. Scan callbacks use bounded memory lookups and updates; there is no per-observation disk write. Saves are grouped at roughly one-minute intervals and on normal app exit. A power loss can lose the most recent cache updates without changing the recording's recovery behavior. A missing, unreadable or malformed history file leaves the app able to record normally.

The cache is independent of recordings. Deleting or discarding a drive does not erase remembered names. To clear it, close Quartermaster completely and remove only `~/quartermaster/wifi-names.json`. On a ready DIY image, use the app's data folder described below. The next session learns names again. Keep this file private if sharing diagnostic files; access-point addresses and names may identify places even though this cache stores no coordinates.
