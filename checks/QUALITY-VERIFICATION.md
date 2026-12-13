Native quality resolution caps
==============================

The native menu advertised resolution and bitrate, but playback negotiation sent
only the bitrate. A low bitrate could therefore still trigger expensive full-size
software video conversion. The queue now derives resolution conditions from the
same preset table used by the menu, on every remote source negotiation (including
quality changes, retries and next/previous items). Auto/custom bitrate values keep
their previous behavior. Resolution limits are maxima; aspect ratio remains the
server's responsibility. Existing codec and hardware restrictions are retained.

Regression tests cover presets, previously unrestricted codecs, transcoding output,
existing stricter hardware limits, audio profiles, immutable base profiles, and
returning to Auto. CI runs these on the existing JUnit platform dependencies.
No new dependency, permission, codec library or publishing trigger is introduced.

Server comparison, 13 December 2026
---------------------------------

Read-only PlaybackInfo requests (IsPlayback=false; no stream fetched) against the
home server for Moana and Project Hail Mary at 6 Mbps produced HLS URLs without
MaxWidth/MaxHeight for bitrate-only requests. Adding required video codec width
and height conditions produced MaxWidth=1280 and MaxHeight=720 for both titles.

Separate video-only 30-second software-encoding samples at 720p/6 Mbps completed
in 11.0/12.6 seconds. Moana's 1080p/8 Mbps sample took 44.6 seconds, below realtime.
These measurements justify testing a real 720p fallback; they do not establish
the cause of the originally reported Fire Stick pauses or validate full playback.
The observed older Moana session copied video and converted audio above realtime.

Device acceptance remains required after a separately approved manual release:
select 720p/6 Mbps, confirm the server's actual output dimensions, replay the same
problem scenes in both titles, and check sustained encoding speed and buffering.
Audio diagnosis is deferred at the user's request. No installed app was changed.
