# Changelog — NuvioTV Lite Edition

All notable changes to the Lite Edition are documented here. Versions use the
`X.Y.Z-lite` scheme; every release ships per-ABI APKs and receives in-app OTA updates.

Release tags are `v<versionName>` (e.g. `v2.0.0-lite`) and are derived from the
build itself. The in-app updater compares the release tag against the installed
`versionName`, so tags must stay version-shaped and every new version must be higher
than the last one shipped. Stable releases are published as full releases; betas
(`X.Y.Z-beta.N-lite`) are published as prereleases and only reach the Beta update
channel.

Lite numbering restarted at 2.0.0 after 1.4.10; it is independent of upstream's version.

## v2.5.3-lite — 2026-12-31

**Happy New Year 2027!** This release brings artwork-colored backgrounds, a new glass sidebar, and smoother Details and Home screens.

### New in Lite
- The animated launch intro is now on by default, and you can turn it off under Settings → Advanced → Startup & exit.

### Synced with upstream NuvioTV (1.2.0)
- [upstream] Modern Home and Details gain optional Cinematic and Dominant Color background modes taken from the artwork. @tapframe @skoruppa
- [upstream] The modern sidebar can use dark or light glass. @skoruppa
- [upstream] Details does less work when you open long-running series, change seasons or scroll. @skoruppa
- [upstream] The Home hero keeps its picture until the next one has loaded, and Classic and Grid heroes now blend between pictures. @skoruppa
- [upstream] The Classic focus gradient appears sooner and matches Continue Watching cards. @skoruppa
- [upstream] Age rating and language stay on Home when ratings arrive, and stored MDBList ratings show with the first Details frame. @skoruppa
- [upstream] DTS-HD MA and DTS:X passthrough works again in MKV files. @halibiram @skoruppa
- [upstream] Video files served at a playlist address now play. @joaotolovi @skoruppa
- [upstream] Your chosen audio track survives a player rebuild, and skip times are looked up again after a failed request. @skoruppa
- [upstream] Back from a playback error opens the streams of the current episode and keeps the content language. @deejay189393 @skoruppa
- [upstream] AutoSync aligns sparse subtitles to exact cue starts. @skoruppa
- [upstream] Controls and subtitles keep their size when the display resolution changes. @halibiram
- [upstream] Selecting a recent search no longer crashes, and layout descriptions stay visible during setup. @halibiram
- [upstream] Nuvio Sync stays selected and loads its progress, and changing source keeps local progress and reloads the library. @kernexshadow @skoruppa
- [upstream] Trakt profile loading no longer races with profile switches. @tapframe
- [upstream] Collections stop endlessly requesting a page that failed, and add-ons with malformed behavior hints can be installed. @skoruppa

### Kept lean for Lite
- Background modes stay off by default and use smaller textures and a smaller color cache on devices with 2 GB of RAM or less.
- On those devices, Details prepares fewer off-screen sections and the Classic focus gradient waits until scrolling stops.
- Episode cards combine the new lighter text drawing with Lite's reused text styles.
- In-app trailers and Android TV launcher channels stay off.

## v2.5.2-lite — 2026-12-26

**Library statuses and steadier playback:** Your library now tracks Watching, Completed and more, Details opens straight on the right episode, and stalled playback recovers by itself.

### New in Lite
- Library statuses update themselves from what you watch in Lite too, without scanning unrelated history.

### Fixed in Lite
- Devices with 2 GB of RAM or less now use the low-memory Usenet profile by default, and you can switch back in settings.

### Synced with upstream NuvioTV (1.2.0-beta.10)
- [upstream] The library gains Watching, Plan to Watch, On Hold, Completed and Dropped statuses that sync across devices, with a filter and one-press add. @tapframe @skoruppa
- [upstream] Details opens directly on the right episode with less flicker and far fewer redraws while scrolling. @skoruppa
- [upstream] Playback that stalls with a full buffer rebuilds itself and keeps your chosen subtitle. @skoruppa
- [upstream] Redirected streams seek faster, and streams that require HTTP/2 now play. @halibiram
- [upstream] Subtitle, timeline, sidebar and library screens redraw less, and settings storage opens later at startup. @Niklaus1911
- [upstream] AutoSync rejects false matches between different cuts, remembers its result when a stream link changes, and works with external ASS subtitles in libass. @kernexshadow @DavidVamaiotu @skoruppa
- [upstream] Only the selected PGS subtitle track is decoded, which lightens large remuxes. @marezezelj
- [upstream] Frame rate matching handles interlaced video and passes the declared MKV frame rate to the decoder. @ysosrs123 @kernexshadow
- [upstream] Fixes for Dolby Vision 8.03 MKV seeking and VC-1 on the Xiaomi TV Box S (2nd Gen). @halibiram @PauloGabrielFigueiredo
- [upstream] The next episode prefers the add-on you are watching, and its card also shows after short credits. @uHleaf @Niklaus1911
- [upstream] Continue Watching respects exact airtimes, and Home hides catalogs that need input you cannot give there. @Niklaus1911
- [upstream] Modern Home rows fade under the hero, and focus returns to the last item you used. @skoruppa
- [upstream] Trakt downloads only changed lists and respects rate limits, and marking a whole show sends only missing episodes. @skoruppa @Niklaus1911
- [upstream] MDBList uses its newer scrobbling with an adjustable watched threshold. @skoruppa
- [upstream] Plugin streams show their provider logo, and providers removed from a repository are cleaned up. @WhiteGiso @crafty991 @halibiram
- [upstream] Trailer cards show add-on descriptions and translated trailer types. @skoruppa
- [upstream] Right-to-left layouts, Arabic punctuation and Latin Serbian subtitles display correctly. @haveAnIssue @halibiram @M1ck0
- [upstream] The optional launch intro runs on its own thread, and the Nuvio Engine is updated to 0.1.9. @skoruppa @tapframe
- [upstream] Translation updates for Arabic, Brazilian Portuguese, Dutch, French, German, Greek, Hungarian, Italian, Japanese, Latin American Spanish, Slovak, Slovenian, Spanish and Vietnamese.

### Kept lean for Lite
- AutoSync no longer prepares its references during playback start on low-RAM devices, and does it off the main thread elsewhere.
- Continue Watching, episode and calendar cards reuse their text styles instead of rebuilding them on every focus move.
- Modern Home rows outside the new fade zone are not redrawn while scrolling.
- In-app trailers and Android TV launcher channels stay off, and the launch intro stays optional.

## v2.5.1-lite — 2026-12-15

**Faster Home and smarter subtitle sync:** Home opens sooner and scrolls more smoothly, and AutoSync applies corrections while it is still searching.

### New in Lite
- The animated launch intro is optional and off by default, under Settings → Advanced → Startup & exit.

### Fixed in Lite
- The new library badge builds its lookup off the main thread, so large libraries do not stall Home.

### Synced with upstream NuvioTV (1.2.0-beta.6)
- [upstream] Home prefetches its first catalogs, redraws only the focused card, and keeps the hero backdrop alive between focus moves. @Niklaus1911
- [upstream] Switching profiles no longer mixes Continue Watching, watched badges, shuffle or hero art between profiles. @Niklaus1911
- [upstream] AutoSync corrects embedded-subtitle timing progressively and handles different cuts, and Audio Sync matches speech more reliably. @DavidVamaiotu
- [upstream] The CC button gains a subtitle sync panel and a quick subtitle toggle. @skoruppa
- [upstream] Trakt sync is rebuilt on stored snapshots, so it fetches only what changed once Lite has a Trakt key. @skoruppa @kernexshadow
- [upstream] Catalog cards mark titles already in your library, with a setting to turn the badge off. @skoruppa
- [upstream] Usenet gains ordered filters, sorting, languages, title search, and per-indexer User-Agents, categories and timeouts. @haaihond @kernexshadow
- [upstream] Auto frame rate now detects the frame rate of HLS streams. @halibiram
- [upstream] Right-to-left subtitles show brackets, punctuation and numbers in the right order. @halibiram
- [upstream] Playback can continue without sound when the audio track's DRM fails. @WhiteGiso
- [upstream] Stream info shows Dolby Vision enhancement layer and CM version. @kernexshadow
- [upstream] Percentage-only resumes use the stream's real duration and no longer flash the first frame. @kernexshadow @skoruppa
- [upstream] Premiere cards gain descriptions and tighter matching, with settings to hide premieres and the calendar. @skoruppa
- [upstream] Details focuses the Next Up episode, and catalog order and collections move to Content & Discovery. @DAnaeto @skoruppa
- [upstream] Unwatched-thumbnail blur runs at a quarter of the size, and the Nuvio Engine is updated to 0.1.8. @kernexshadow @tapframe
- [upstream] Fixes for TrueHD crashes on 32-bit devices, Blu-ray seeking, a shrinking hero list and profile deletion. @halibiram @Niklaus1911
- [upstream] Fixes for the Chromecast keyboard freeze in Search, false debrid "link expired" errors, season focus and collection scrolling. @kernexshadow @rjshrjndrn @halibiram @uHleaf
- [upstream] Translation updates for Arabic, Croatian, Dutch, French, Greek, Hebrew, Hungarian, Italian, Latin American Spanish, Polish, Romanian, Serbian, Slovak, Slovenian, Swedish, Turkish and Vietnamese.

### Kept lean for Lite
- Low-RAM devices load two catalogs at startup instead of four, so Home does not spike memory.
- Catalogs stay cached for five minutes on top of upstream's new startup prefetch.
- In-app trailers stay off, including upstream's new direct-URL addon trailers.
- Android TV launcher channels stay off, including in upstream's new deferred startup.

## v2.5.0-lite — 2026-12-04

**Episode Calendar:** a new agenda and month view tracks upcoming episodes of the series you follow, and premieres of library series appear in Continue Watching.

### Fixed in Lite
- A Kotlin compile break in upstream's MKV chapter loader is fixed for Lite's OkHttp, so chapters keep loading.

### Synced with upstream NuvioTV (1.2.0-beta.5)
- [upstream] Episode Calendar with agenda and month views, premiere badges and new-season markers that follow your watch history, Simkl and MDBList. @tapframe @skoruppa
- [upstream] Continue Watching shows premieres of never-watched library series and drops stale or finished resumes. @skoruppa @ofers
- [upstream] ClearKey DRM streams play on ExoPlayer and libmpv, and Watch Party shares the host's keys with guests. @WhiteGiso
- [upstream] Usenet and media server results can use the Debrid formatting templates, and Usenet matching keeps same-name series apart. @kernexshadow
- [upstream] Optimized update installs are now opt-in and ask for confirmation the first time. @kernexshadow
- [upstream] The Modern layout gains optional poster labels, Classic cards auto-scroll descriptions, and the hero auto-advances while focused. @skoruppa
- [upstream] P2P can use a memory-only torrent cache, and the Nuvio Engine is updated to 0.1.7. @skoruppa @tapframe
- [upstream] MPV defaults to hardware-direct decoding on mpv-android-lib 0.2.2, and playback requests retry blocked User-Agents. @skoruppa @halibiram
- [upstream] Addon subtitles served as ZIP archives or season packs load the right file. @kernexshadow
- [upstream] Startup does less work in meta mapping, MDBList and catalog cards, with regenerated baseline profiles. @skoruppa @kernexshadow
- [upstream] MKV Cues are read in one request and MDBList ratings show with the first details frame. @kernexshadow
- [upstream] Full RTL support across focus, animations, gradients, icons and web config pages, plus Hebrew. @haveAnIssue
- [upstream] Fixes for buffering pause, MPV startup pause and content warnings, Discover pagination, addon delete crash, collection hero video and binge chapters. @DAnaeto @KhooLy @kernexshadow
- [upstream] Translation updates for Arabic, Dutch, French, Greek, Hungarian, Italian, Latin American Spanish, Polish, Romanian and Slovak.

### Kept lean for Lite
- Cold start still publishes the restored account before validating it, now without upstream's removed auth diagnostics.
- Home still skips the episode-shuffle pipeline until a show has shuffle on, with the new premiere overlay applied on top.

## v2.4.7-lite — 2026-11-26

**Built-in Usenet and Audio Sync:** Lite now streams from your own NNTP providers and Newznab indexers, and can sync subtitles to the spoken audio.

### Fixed in Lite
- Continue Watching artwork that failed to load retries after a minute instead of staying blank.

### Synced with upstream NuvioTV (1.2.0-beta.4)
- [upstream] Built-in Usenet plays releases on-device from your own providers and indexers, with ranking, automatic fallback, a connection tuner and HUD stats. @haaihond @kernexshadow @ram130
- [upstream] Audio Sync can retime a subtitle to the spoken audio when AutoSync keeps its original timing, off by default. @DavidVamaiotu @skoruppa
- [upstream] Simkl rewatches are tracked as separate runs, with a prompt that asks before starting one. @Judzim
- [upstream] Blu-ray disc playback gains LPCM, DTS-HD, TrueHD and PGS track support plus a disc titles picker. @kernexshadow
- [upstream] ASS/SSA subtitles keep their own style and sizing on libass and MPV, with a format badge in the subtitle list. @skoruppa @Laskco
- [upstream] Collections, folders, catalogs and MDBList ratings reorder with a shared drag list, and the collection editor guards unsaved changes. @halibiram
- [upstream] A hardware image decoding setting stops the GPU texture cache growing on Android 11 4K TVs. @skoruppa
- [upstream] Collection cover fetches are bounded and posters decode at card size to cut Home memory. @Hatem-Slman @skoruppa
- [upstream] Details screens draw their skeleton, background and hero gradient more cheaply and scroll without stalls. @skoruppa
- [upstream] Series show a watched toggle in the hero, and cast filmography filters by movies or series. @skoruppa @marezezelj
- [upstream] Plugin stream types are honored, Dolby Vision L5 offset zeroing is an opt-in setting, and VC-1 decoder failures fall back to the next source. @KhooLy @halibiram @DavidVamaiotu
- [upstream] Fixes for source switching position, the audio-track key over disc titles, process-death episode restore, debrid ampersand filenames, show-chapters sync and same-day upcoming order. @skoruppa @ofers @DAnaeto @kud
- [upstream] Translation updates for French, Croatian, Hebrew, Hungarian, Latin American Spanish, Turkish, Polish and Arabic.

### Kept lean for Lite
- Loading skeletons stay static on Lite, now also for upstream's new non-recomposing shimmer.
- Low-RAM devices still skip poster revalidation, now through upstream's bounded cover fetcher.
- Addon stream fetches stay bounded by device tier alongside the new Usenet search job.

## v2.4.6-lite — 2026-11-19

**Plex, Silo and ratings:** Plex Media Server and Silo join the media servers, and titles and episodes can be rated on Simkl or MDBList.

### Fixed in Lite
- In-app updates install again on Android 9 and 10 TVs such as the Mi Box S, though this one release must be installed manually if the update shows a signature mismatch.

### Synced with upstream NuvioTV (1.2.0-beta.2)
- [upstream] Plex Media Server and Silo can be added as media servers, with shared sign-in screens and Jellyfin/Emby sign-ins kept per profile. @ysosrs123 @skoruppa
- [upstream] Titles and episodes can be rated with stars, synced to Simkl or MDBList, with a ratings source picker in settings. @tapframe
- [upstream] Trailers can show subtitles styled like the player's, off by default and limited to your preferred languages. @unsuns06 @skoruppa
- [upstream] A home trailer keeps playing on the details page, pauses under cast or network pages, and a new hero trailer location keeps posters collapsed. @skoruppa
- [upstream] Season tabs can show season posters, and external episode ratings follow the add-on's episode order. @skoruppa
- [upstream] The player subtitle list shows the Stremio subtitle label as the title and no longer resolves every language on each menu build. @skoruppa
- [upstream] Streams with proxy headers may use HTTP/2 and retry once over HTTP/2 after a 403. @blueocean2308
- [upstream] Low-RAM devices keep the configured back buffer unless DV7 conversion runs. @halibiram
- [upstream] Fixes for Continue Watching focus after playback, sidebar focus while Home loads, RTL hero and avatar layouts, talk-show cast credits and ambient-mode settings sync. @kernexshadow @skoruppa @Yosi-Brown
- [upstream] Translation updates for Portuguese (Portugal), French, Turkish, Vietnamese and Slovak. @affcosta7 @SK-Gits @halibiram @blueocean2308 @mmsw91

### Kept lean for Lite
- Plex and Silo artwork helpers are created on first use instead of at app start.
- Trailer letterbox detection stays off on low-RAM devices, now covering the new home-to-details trailer layer too.
- Trailer settings collectors still only start in builds with in-app trailers.
- A DV7 conversion on a constrained device starts with no back buffer instead of waiting for the first frame to drop it.

## v2.4.5-lite — 2026-11-16

**Subtitle styling:** fonts, backgrounds, shadows, colours and outline width now have a live-preview editor, and you can import fonts from your phone.

### Synced with upstream NuvioTV (1.2.0-beta.1)
- [upstream] Subtitles gain a live-preview appearance editor, phone font import, and font, background, shadow, colour, position and outline-width controls. @tapframe @skoruppa
- [upstream] AutoSync matches ASS/SSA subtitles by their dialogue, reapplies after a player rebuild and stays quiet unless the subtitle does not fit. @skoruppa @DavidVamaiotu
- [upstream] Player chapters have settings for both engines plus a chapter-title toggle, moved under Player Interface. @skoruppa
- [upstream] Stremio player and library tracking add-ons are supported, with a consent prompt on the QR page. @skoruppa
- [upstream] Continue Watching gains a setting for what selecting an item opens, keys cards by show, and refreshes when an upcoming episode airs. @skoruppa @kernexshadow
- [upstream] Updates warn that an optimized install closes the app, offer the system installer, reopen the app afterwards and stop asking once cancelled. @kernexshadow @tapframe @halibiram
- [upstream] The memory budget is snapshotted once at startup and sized from the standard heap on low-RAM TVs, for both playback buffers and the image cache. @oleglucic
- [upstream] HLS streams missing SPS/PPS get an init segment, and HDR is detected from the decoder input format and the HEVC alternative-transfer SEI in MKV. @skoruppa @kernexshadow
- [upstream] An auto-selected source whose debrid result cannot be played now falls back to the next one, on the current episode and the next. @skoruppa
- [upstream] Skip-intro queries Anime-Skip for Kitsu and MAL without an IntroDB mapping and picks the most complete entry. @skoruppa
- [upstream] The home hero description auto-scrolls at a reading pace instead of a fixed speed. @skoruppa
- [upstream] Fixes for playback position on source switch, expired saved links, episode restore after process death, forced AC-3, letterbox bars and Cantonese subtitles. @skoruppa @halibiram @kernexshadow
- [upstream] Focus and scrolling fixes across collections, profiles, add-ons, search, library, settings and the stream list. @oathzed @tapframe @skoruppa @kernexshadow
- [upstream] RTL value ordering is corrected in sliders, subtitle offsets, network tests and stream info. @haveAnIssue
- [upstream] mpv-android-lib moves to 0.2.1, and TorBox alternative-hash cache answers are matched. @skoruppa @WhiteGiso
- [upstream] Translation updates for Arabic, Lithuanian, Indonesian, Japanese, Hungarian, Dutch, French, Polish, Hebrew, Turkish, Spanish, Swedish, Slovak and Bengali. @ii-g @blueocean2308 @SK-Gits @haveAnIssue @aicon @scheperr @mmsw91 @omavel @Joe00011 @TanvirSdq @svartolina @halibiram

### Kept lean for Lite
- The rebuilt memory budget keys on physical RAM, so a 2 GB box keeps Lite's clamped buffers instead of the full heap-ratio budget upstream would hand it.
- Plugin source names render once per provider group rather than once per stream row.
- The home hero description reuses its cached text style instead of allocating one per recomposition.
- Lite registers the new post-install relaunch receiver, so an update started from Lite reopens the app on Android 9 and older.

## v2.4.0-lite — 2026-10-31

**ASS subtitles on video:** libass can now draw styled subtitles straight onto video frames, with a render-mode setting.

### Synced with upstream NuvioTV (1.1.0-beta.9)
- [upstream] libass subtitles can render onto video frames, stay aligned with the video, and no longer stall playback when busy. @skoruppa @kram00n
- [upstream] Skip-intro intervals come from chapter titles, and the skip button no longer flickers or resets. @skoruppa
- [upstream] Simkl and MDBList playback tracking no longer spikes CPU and memory during scrobbles. @halibiram
- [upstream] Plugin sync runs after add-ons and watch progress load, pinned to the profile that started it. @halibiram
- [upstream] The modern home no longer recomposes entirely when hero enrichment arrives. @oleglucic
- [upstream] Posters load when a DNS VPN is the active network. @tharun634
- [upstream] The player dims controls on HDR video, supports Bluetooth media keys on mpv, and releases the decoder in the background. @kernexshadow @kram00n @oleglucic
- [upstream] Stream audio delay is scoped to the audio language, and player badges detect codecs more reliably. @qwertyuiop8899 @skoruppa
- [upstream] Fixes for live-stream resume, episode autoplay, USB audio tunneling, mpv HTTP retries, MKV tracks and trailer black screens. @NivinCNC @oathzed @kernexshadow @oleglucic
- [upstream] Debrid language detection, SDH stripping, Jellyfin lookups and focus restoration across add-on and settings screens are fixed. @kernexshadow @ysosrs123 @oathzed
- [upstream] Screen-reader labels, RTL formatting fixes, and translation updates for Hebrew, French, Turkish, Greek, Vietnamese, Slovak and Bulgarian. @thebetterfarhan @haveAnIssue @SK-Gits @halibiram @nosvasedis @blueocean2308 @mmsw91 @viiktr

### Kept lean for Lite
- Upstream's indexed Simkl lookups replace Lite's own anime-movie precompute, and the diagnostics report uses the same index.
- Low-memory devices keep skipping poster revalidation while gaining upstream's DNS-VPN connectivity fix.

## v2.3.1-lite — 2026-10-22

**Background updates:** Lite downloads new releases in the background and can install them silently while the TV is idle on Android 12+.

### Synced with upstream NuvioTV (1.1.0-beta.8)
- [upstream] Updates download in the background, install silently when idle on Android 12+, and compile at install time. @kernexshadow
- [upstream] Player chapters show as marks on the progress bar with a chapters panel, read from Matroska files on ExoPlayer too. @kernexshadow
- [upstream] libass moves to a faster atlas-based renderer with a render-scale setting and tunneled-playback support. @skoruppa
- [upstream] The player shows badges for what is playing, with a choice of badge pack. @tapframe
- [upstream] A separate subtitle style applies to HDR and Dolby Vision video, detected from the HEVC stream when needed. @kernexshadow
- [upstream] The streams screen shows resume progress, plugin source names and per-stream audio delay. @WhiteGiso @skoruppa @qwertyuiop8899
- [upstream] Switching or deleting a profile no longer leaves its screens, data or watched toggles behind. @deejay189393
- [upstream] Media-server title lookups take one request per title, and MDBList lists load in full and start hidden. @ysosrs123
- [upstream] Fixes for detail ratings, movie resume state, logo overlap, episode checkmarks and the continue-watching cache. @kernexshadow @oathzed @skoruppa
- [upstream] Watch parties let phones on the same profile chat. @tapframe
- [upstream] Translation updates for French, Spanish, Portuguese, Hebrew, Polish, Slovak, Hungarian and more. @SK-Gits @IberianSoldierPC @gu-css @haveAnIssue @skoruppa @blueocean2308 @Omavel

### Kept lean for Lite
- The Sentry SDK and its native libraries are no longer packaged in Lite, which never started crash reporting anyway. @oxxamclaude-art
- Background update jobs are not persisted across reboots on Lite, which has no boot receiver, and reschedule on the next launch.
- Updates are still checked against the installed app's signing certificate before any install, silent or not.

## v2.3.0-lite — 2026-10-17

**Jellyfin and Emby:** add your media servers under Settings to browse, play and sync watched state alongside your add-ons.

### Synced with upstream NuvioTV (1.1.0-beta.7)
- [upstream] Jellyfin and Emby servers with library browsing, direct play or transcoding, and watched-state sync. @tapframe
- [upstream] Watch parties (experimental) sync playback with friends through an invite code or QR. @tapframe
- [upstream] Ambient Mode shows a backdrop slideshow when the app sits idle, on by default after 5 minutes. @tapframe @ram130
- [upstream] Subtitle AutoSync now works on the libmpv engine and decodes add-on subtitles with charset detection. @kernexshadow
- [upstream] MDBList dynamic and liked lists appear in the Library. @kernexshadow
- [upstream] Frame rate matching prefers clean refresh multiples and reruns after episode or source switches. @ysosrs123
- [upstream] Playback sockets use TCP_NODELAY and a larger receive window, and parallel chunks live off the Java heap. @ysosrs123
- [upstream] Modern home uses a lighter card and no longer recomposes on every D-pad move. @deejay189393
- [upstream] Subtitles stay above the player controls and the next-episode card, and their offset previews in the overlay. @ram130 @halibiram
- [upstream] Fixes for audio fallback loops, stale filenames after a stream switch, usenet failover info and torrent recovery. @kernexshadow
- [upstream] Binge-group selection matches on filename, and episodes can be stepped through in the options overlay. @skoruppa @ram130
- [upstream] Translation updates for Hungarian, Italian, Polish, Turkish, Greek, Hebrew and more. @peterdeme @WhiteGiso @skoruppa @halibiram @nosvasedis @blueocean2308 @uHleaf

### Upstream's new work kept off the hot path
- Ambient Mode fetches its slides 30 seconds before the screensaver starts instead of on every launch.
- Media-server sync services start on a background thread instead of during app startup.
- Media-server catalogs bypass the add-on catalog cache.

## v2.2.0-lite — 2026-10-07

**Subtitles that sync themselves:** turn on Auto Sync Subtitles under Settings → Playback →
Subtitles to retime add-on subtitles against the ones embedded in the video.

### Synced with upstream NuvioTV (1.1.0-beta.4)
- [upstream] Subtitle AutoSync for add-on subtitles, off by default. @DavidVamaiotu
- [upstream] A global landscape poster mode across every layout and screen. @skoruppa
- [upstream] MDBList lists in the Library, with external lists, list selection and release-date sorting. @kernexshadow
- [upstream] MDBList ratings are cached on disk and show in TMDB collections and the Grid hero. @skoruppa
- [upstream] Next-episode sources can preload, and a saved binge group plays as soon as it appears. @skoruppa
- [upstream] Parallel connections over HTTP/2 now open one socket each instead of sharing one. @ysosrs123
- [upstream] Nuvio Engine 0.1.4 fixes the P2P cache path, and a new ExoPlayer build fixes native crashes. @tapframe @halibiram
- [upstream] Back after a finished episode or a binge-group skip now behaves, and libmpv errors show their cause. @halibiram
- [upstream] Season tabs scroll with edge pinning, stream focus stays put, and libass works in ExoPlayer. @halibiram @skoruppa
- [upstream] Screen-reader labels, RTL input fixes, new Bengali and Croatian, and many translation updates. @thebetterfarhan @uHleaf @haveAnIssue @TanvirSdq @CroniX-Business @nosvasedis @blueocean2308
- [upstream] The player timeline no longer recomposes for the live flag, and Watch Next waits for playback to stop. @halibiram

### Upstream's new work kept off the hot path
- The stream list stays paged on every add-on response instead of only the first.
- The MDBList ratings disk cache loads off the main thread, is thread-safe, and is capped at 2,000 titles.
- Portrait poster cards no longer carry an unused crossfade.
- Landscape card gradients skip the offscreen layer, and grid clearlogos decode at card size.
- mpv debug log lines are dropped on arrival instead of being processed first.

## v2.1.0-lite — 2026-09-29

**P2P is back:** Lite now streams torrents on upstream's new Nuvio Engine. Turn it on under
Settings → Playback → P2P. It runs inside the app instead of as a separate 41MB TorrServer
process, adds about 4MB to the download, and nothing of it loads until you use P2P.

### P2P streaming on the Nuvio Engine
- [upstream] TorrServer is replaced by the Nuvio Engine: torrent streams get a
  Soft / Balanced / Fast profile, keep a 2 / 5 / 10GB on-device cache for faster replays, and
  the cache can be cleared from settings. @tapframe
- Lite ships the engine for the first time. The APK grows by 4.4MB on arm64 and 3.5MB on 32-bit
  ARM, against the 41MB TorrServer binary Lite used to leave out, and its native library loads
  only when a P2P stream starts.

### Synced with upstream NuvioTV (1.1.0-beta.2)
- [upstream] Episode shuffle: pick a random episode from a series, keep shuffling across player
  sessions, and see shuffled shows in Continue Watching. @tapframe
- [upstream] MDBList ratings on the home hero and Continue Watching, with a sortable provider
  order, fetched a row at a time; Continue Watching shows episode ratings. @skoruppa
- [upstream] Settings are regrouped into focused sections with titled cards. @tapframe
- [upstream] Streams that only carry a YouTube id now play, and YouTube no longer hangs on a
  timeout or a gated page. @deejay189393
- [upstream] Simkl is a third More Like This source, custom poster URLs can be turned on per
  screen, and the landscape clearlogo is a toggle. @skoruppa
- [upstream] The detail page keeps its place and focus when you come back from a studio,
  person, collection, trailer or episode, holding Down scrolls it, and each row keeps its
  scroll position. @halibiram
- [upstream] Debrid picks the file for the episode you asked for, live TV EPG stays out of the
  episode list, parallel streams no longer send the user agent twice, and resolution matching
  checks frame rate first. @tapframe @WhiteGiso @ysosrs123
- [upstream] A device-local toggle for true black letterbox bars, Fit/Fill only while
  playback is tunneled, and audio delay of ±60s with press-and-hold. @halibiram @uHleaf
- [upstream] Source chips shimmer while loading and the spinner is a plain arc, which drops
  the Lottie library. @tapframe
- [upstream] Home rows keep their window on the focused card after a refresh, and the hero no
  longer shows another film for a frame. @Telkaoss
- [upstream] RTL text direction fixes, and Spanish, Hebrew, Chinese, Slovak and Polish
  translations updated. @haveAnIssue @IberianSoldierPC @blueocean2308 @muichunlim @mmsw91

### Upstream's new work kept off the hot path
- Episode shuffle sits between the home state and the screen. Until a show has shuffle on,
  home state now passes straight through, instead of every update and every playback progress
  save re-grouping the whole watch history on the main thread.
- The detail rows upstream now anchors (cast, trailers, More Like This, collections, studios,
  comments, episodes) read their scroll position during composition, so each whole row
  recomposed on every D-pad step. They now read it only when the row's items change.
- Home and collection row titles, cast names and hero credits cache their text direction
  instead of re-scanning each string on every recomposition.
- Upstream's deeper parallel prefetch in performance mode has a floor of twice the connection
  count, which goes past the parallel-chunk ceiling on a 2GB box. Constrained devices keep the
  previous depth; the ceiling itself did not move.
- Cached catalogue rows only read the per-screen poster settings when a custom poster pattern
  is set.

### Loading posters no longer vanish into the background
- A poster still loading shows a faint outline in the card's shape that breathes until its image
  arrives. With pure black surfaces the card fill is the page colour, so a loading card used to be
  invisible. Covers the classic and grid cards, the Modern home cards and Continue Watching.
- The breathing is one shared clock that runs only while a loading poster is on screen, redraws
  just those cards about 30 times a second, and stops on its own once they have loaded, so a
  settled home screen draws no frames. A poster that failed keeps a still outline instead.

## v2.0.0-lite — 2026-09-23

**Choose your updates:** go to Settings → About → Update channel. **Stable** (the default) gets
tested releases only; **Beta** also gets early builds that may contain bugs, starting with the
next Lite beta.

### Version 2.0.0
- Lite moves to a clean 2.0.0 numbering. Installed 1.4.x builds see it as a normal update.

### Synced with upstream NuvioTV (1.1.0-beta.1)
- [upstream] MDBList accounts: sign in from the tracking settings page by device code, then sync
  watched history, playback progress and scrobbles, and browse your MDBList watchlist and static
  lists in the Library. Ratings requests are batched and reused. @tapframe
- [upstream] Custom poster URL patterns (RPDB-style, including btttr) in Layout settings, set from
  the TV or a phone via a QR page. Custom posters fall back to the addon's own art when they fail
  to load, and cover home rows, Continue Watching, collections and the Library. @skoruppa
- [upstream] The VOD disk cache no longer needs the custom buffer engine, reads are buffered
  instead of 184 bytes at a time, cache writes move off the read path, and the cache is cleared
  after playback. Buffer defaults, native memory tiers and the back-buffer share were retuned, and
  the forced MP4 chunk session is gone in favour of an extractor moov fix. @Ramon @halibiram
- [upstream] The detail page no longer jumps when you come back from a studio, network, cast
  member, Similar or Collection, the next-to-watch season is kept after the last episode, and
  closing extra player controls with Back returns focus to Play. @halibiram
- [upstream] The home hero shows the focused row's version of a title and no longer flashes a
  different film after a refresh. @Telkaoss
- [upstream] Simkl history marks, episode runtimes and lagging fetches match mobile. @Matt
- [upstream] RTL navigation fixes in the Library and on focus buttons; the TMDB release-date
  override is removed; Greek, Vietnamese and Polish strings updated. @haveAnIssue @skoruppa
  @nosvasedis @blueocean2308

### Upstream's new work kept inside this edition's limits
- The buffer ceiling that keeps a 2GB box from being killed mid-playback still applies under
  upstream's new playback floor, and the Dolby Vision conversion budget is now sized off that
  capped budget.
- Catalogue rows are still served from this edition's short in-memory cache. Custom poster URLs
  are applied when a row is handed out rather than stored with it, so changing the pattern shows
  up straight away without refetching every row.
- Continue Watching and Upcoming on the Classic and Grid home layouts no longer rebuild their
  poster list on every recomposition once a custom poster pattern is set.
- The MDBList ratings cache upstream introduced is capped at 512 titles instead of growing for the
  whole session, as the previous per-title cache already was.

### Resource sizing follows the device; dropped work stays dropped
- The poster cache share and the decode, catalogue and stream-search fan-out were sized for a
  1GB stick on every device this edition ran on. They now follow the device, so a 2GB box — the
  common Android TV class — no longer loads its home screen and searches streams at the pace
  written for a TV stick, and the cut that governs them moved from 2.5GB to 1.6GB.
- What this edition skips, it still skips at any RAM size: animated poster decoding, background
  poster revalidation, and resolving every post-play recommendation up front while the video is
  still playing. Those cost work rather than memory, so having RAM spare is no reason to start
  doing them.
- The buffer and parallel-chunk ceilings did not move: they are what keeps a 2GB box from being
  killed mid-playback, so they still apply at and below that class.

## v1.4.10-lite — 2026-09-19

### Synced with upstream NuvioTV (1.0.0)
- [upstream] HDR letterbox bars are true black again: the player leaves its letterbox transparent
  so the panel shows black rather than a painted-on dark grey. Amazon devices and the MVP player
  keep the old opaque backdrop. @halibiram
- [upstream] Right-to-left titles and descriptions now sit against the correct edge instead of
  only rendering in the correct order — stream lists, stream cards, content cards, hero
  descriptions, source filter chips and the search dropdown. Profile PIN entry stays
  left-to-right under an RTL locale. @haveAnIssue
- [upstream] Release tooling recognises the `i18n` commit prefix and Vietnamese, and PR builds
  attach the debug APK for direct download. @tapframe

### Upstream's new text-direction work kept off the recomposition path
- The alignment upstream added re-reads each string's bidi direction every time a row recomposes,
  and rebuilds a `TextStyle` with it — on the same list rows this edition already stopped
  recomposing on focus moves, plus the home content cards, the hero carousel and the source
  chips, where it ran per card per frame. The direction and the style it produces are now
  remembered per string, so a focus move or a carousel tick does no bidi scanning and allocates
  nothing.

## v1.4.9-lite — 2026-09-17

### Synced with upstream NuvioTV (0.9.4-beta)
- [upstream] Movies now get skip segments: IntroDB end credits and post-credits scenes are
  detected, skipping the credits stops short of a post-credits scene instead of swallowing it,
  and post-play recommendations fire from the credits rather than a fixed percentage of the
  runtime. The segments are forwarded to external players too. @YLaskco @skoruppa
- [upstream] Long-pressing the selected subtitle track turns subtitles off. @Ramon
- [upstream] Subtitle requests no longer carry stream credentials off the stream's host: Referer
  and Origin are dropped on an HTTPS-to-HTTP downgrade, and only a small allowlist survives a hop
  to a different host. Reloading media routes its subtitles through the same download path.
  @ieno
- [upstream] Switching episodes under MPV no longer saves the new position against the previous
  episode. @ieno
- [upstream] MKV playback follows nested SeekHeads so ExoPlayer can seek in more files, and a
  truncated tail is treated as end of input instead of an error. @halibiram
- [upstream] FFmpeg downmix distortion and unbounded buffer growth fixed. @kernexshadow
- [upstream] Rotten Tomatoes ratings show certified-fresh / rotten and verified-hot / stale
  icons. @tapframe
- [upstream] Addon results render a page at a time instead of all at once, TMDB collection
  ordering is fixed, and continue-watching progress uses the theme accent.
  @skoruppa @tapframe
- [upstream] Anime identification reworked: TVDB resolves Simkl anime IDs, the AniSkip episode
  number is mapped per anime season, anime IDs are only preferred for content that actually has
  them, and IntroDB keeps priority over AniSkip. AniSkip can also be switched off.
  @skoruppa @YLaskco
- [upstream] The unaired next-episode card is hidden while post-play recommendations are showing,
  grid focus no longer snaps back after "See all", and search no longer reopens the keyboard on
  back. @skoruppa @YLaskco @haveAnIssue
- [upstream] Text direction and emoji handling corrected in more places. @haveAnIssue
- [upstream] CloudStream extensions keep working under R8. @halibiram
- [upstream] Turkish, Spanish, Spanish (LatAm), Polish, Dutch and Slovak translations updated.
  @halibiram @IberianSoldierPC @Omavel @skoruppa @Scheperr @mmsw @blueocean2308

### Stream lists stop recomposing on every focus move
- The pagination upstream added reads the last visible row index from inside the list composable,
  so the entire stream list re-ran each time focus stepped to the next row — on the player's
  source panel that happens over live video. The index is now observed outside composition, so
  scrolling triggers the next page without recomposing anything. The per-row text-direction
  styles upstream added to both stream lists are cached as well; they were allocating a fresh
  `TextStyle`, `SpanStyle` and `ParagraphStyle` per card on every recomposition.

### Simkl's new per-season cache is bounded
- The anime-season lookup upstream added caches every parent entry it resolves in a map that is
  never trimmed, alongside the ID and episode caches this edition already bounds. It is now the
  same bounded LRU map, so a long anime session cannot grow it without limit.

## v1.4.8-lite — 2026-09-14

### One unreachable addon no longer stalls every stream search
- Resolving the installed addon list fetched a manifest for every addon that had none cached and
  waited for all of them before the first stream request, so one addon that silently drops
  connections cost the full 30-second connect timeout on every search — measured on a device as
  30.1s of dead air, then eight addons answering in 3.8s. Resolution no longer touches the network,
  so a dead or slow addon cannot delay a healthy one and the fastest sources render first.

## v1.4.7-lite — 2026-09-14

### Synced with upstream NuvioTV (0.9.2-beta)
- [upstream] Play is now gated on whether anything can actually serve the title: with no
  stream addon or scraper that handles it, the hero button reads "Playback unavailable"
  instead of opening an empty stream screen, and the same check guards Continue Watching
  and the episode overlay. @tapframe
- [upstream] Auto-play no longer skips an episode after a next-episode card is dismissed,
  and a duration reading below the current position is ignored instead of being treated as
  the end of the file. @ieno
- [upstream] The next episode's resolved link is no longer saved under the previous
  episode's key, so resuming a series stops handing back the wrong stream. @ieno
- [upstream] Back in search no longer reopens the on-screen keyboard, and returns focus to
  the first card of the row it was in — RTL layouts included. @ieno @haveAnIssue
- [upstream] Binge-group reuse is off by default; it reused a group's first link for every
  episode. @tapframe
- [upstream] Matching display resolution no longer downscales 4:3 1080p content to 720p —
  the smallest mode that still contains the video wins, rather than the nearest by
  pixel distance. @halibiram
- [upstream] Streams sharing a URL are listed under their own names instead of collapsing
  into one row, subtitle/audio preference restoration is fixed for "none" and "original
  audio", watched episodes get a watched icon, and the stream screen and details focus
  restorer were tightened. @skoruppa
- [upstream] Text now picks its direction from its own content rather than the UI locale,
  so Arabic or Hebrew synopses, comments and episode descriptions read correctly in an
  LTR layout. @haveAnIssue
- [upstream] Serbian Latin, Greek, Brazilian Portuguese, Dutch and Vietnamese translations
  updated. @Oleg-lucic @nosvasedis @DaN @Scheperr @blueocean2308

### Playback availability is resolved once per title, not once per frame
- The upstream gate above computes its answer in the body of the detail screen with no
  caching, so every recomposition — and the detail screen recomposes on each focus move —
  re-ran a meta-cache lookup, a scan of every episode in the series, and a scan of every
  addon and its declared resources. The answer only changes when the title or the installed
  sources change, so that is what it is keyed on now. The episode options overlay asked the
  same question twice, and the per-card text-direction styles upstream added to the episode
  and comment lists allocated a new `TextStyle` on every focus move; both are cached.

### Debrid cache checks no longer queue the stream list behind themselves
- With a local debrid resolver active (TorBox, Premiumize), every addon's and every scraper's
  results waited for a cached-availability round trip in the consumer that emits them, so the
  lookups ran one after another and the list filled in over the sum of them — tens of seconds
  on a source-heavy setup, while the provider's own addon, whose streams arrive with ready
  links and need no lookup, stayed instant. Each result now resolves availability alongside
  the fetch that produced it, at up to four lookups at once.

## v1.4.6-lite — 2026-09-09

### Off-heap chunk reads no longer throw once per read
- Upstream's native-allocation work dropped the `supportsByteBufferRead()` check in favour of a
  try/catch, but the catch sits inside the per-read loop while the reader is picked once outside
  it. On a device whose data source can't do off-heap reads that is one exception per read slice,
  for every chunk of every stream — the fallback path was paying for the attempt over and over.
  The reader is now dropped on the first failure and the rest of the chunk goes straight to the
  array path.

### The trailing-moov cache is gone again
- Upstream reverted the non-faststart MP4 `moov` cache it added in 0.9.0-beta, so the 8 MB
  low-tier cap this edition put on it in v1.4.5 goes with it. Files with a trailing `moov` start
  the way they did before the feature landed. Carrying a 400-line extractor upstream deleted was
  not worth the start-up saving to own alone.

### Cards still draw their scrim without a second render target
- Upstream moved the poster logo gradient onto an offscreen compositing layer. The gradient is an
  opaque draw into an empty box, so the pixels are identical either way, and on a grid that layer
  is one extra render target per visible card. Lite keeps the cached brush it has drawn with
  since v1.0.0.

### Parallel connections stay clamped to the memory budget
- The buffer budget now counts the idle buffer pool as well as the in-flight chunks, roughly
  doubling what parallel downloads are charged against the budget — which is the honest number and
  leaves less room on a 1–2 GB box. This edition's clamp on connection count and chunk size still
  applies on top, and the settings screen now estimates the overhead with the same per-tier chunk
  ceiling the player actually allocates, so the figure shown matches the one used.

### Synced with upstream NuvioTV (0.9.1-beta)
- [upstream] First-party API traffic now validates TLS instead of trusting any certificate, and
  the HTTP cache directory is versioned so nothing cached under the old trust-all client is
  replayed. Addon URLs keep the permissive client. @ieno
- [upstream] Player memory: chunk buffers are allocated off-heap when native allocation is on,
  chunk eviction drops the ones behind the playhead sooner, and the debug overlay reports the
  real off-heap figure with a target-buffer breakdown. @halibiram
- [upstream] A VC-1 stream that the decoder rejects now shows the actual decoder error and offers
  a hand-off to the MPV player, rather than being ruled out before playback is attempted.
  @halibiram
- [upstream] Selecting an audio track before the first frame no longer flushes the decoder.
  @halibiram
- [upstream] Search: Back steps back through the search instead of leaving, focus lands on
  Discover on the way out, scroll resets when the query changes, catalog paging is tied to the run
  that started it, and moving down reaches recent searches rather than their remove buttons. @ieno
- [upstream] A splash screen on startup, gated by where you are actually going, using the current
  profile's branding. @skoruppa @tapframe
- [upstream] Themes: custom static colours and a custom member gradient, applied to focus rings and
  the stream panel, with the home rows, hero carousel and classic collections all respecting it.
  @tapframe @skoruppa
- [upstream] Rendering: content cards, the focus gradient and the marquee text do less work per
  frame, and row focus indices no longer live in a snapshot map that invalidated on every write.
  @skoruppa
- [upstream] Focus fixes for the hero on classic and grid home, classic home collections, the
  sources side panel, and Continue Watching no longer rebuilds when the profile changes. @skoruppa
- [upstream] New defaults: Libass on, forced subtitles and SDH stripping on, blur behind the
  episode options overlay, a 10 second autoplay timeout, and last stream link reuse for an hour.
  @skoruppa
- [upstream] `.ass` subtitle tracks are hidden in the Post Play window. @skoruppa
- [upstream] Pure Black / OLED surfaces use an opaque modern menu panel. @skoruppa
- [upstream] Translations updated for Polish, Russian, Dutch, Vietnamese and Spanish.
  @skoruppa @zamalatb @blueocean2308 @IberianSoldierPC

## v1.4.5-lite — 2026-09-04

### The new trailing-moov cache no longer costs a 32 MB allocation
- Upstream added an in-memory cache for a non-faststart MP4's trailing `moov` atom, which lets
  playback replay it from RAM instead of re-fetching the end of the file, and drop the download
  chunks that atom overlaps. The cache is worth it while the atom is small next to a chunk — on
  the low tier a chunk is at most 16 MB, so upstream's 32 MB ceiling would trade a bigger
  allocation for a smaller one, and a single 32 MB array is the kind of allocation that gets a
  2GB box killed. The cap is 8 MB there, which still covers ordinary files; a larger atom streams
  through the way it did before.

### Half-size poster decoding is no longer a setting you can lose
- Upstream's new RGB565 toggle chooses poster quality over poster bytes. Lite and any low-tier
  device keep the halved bytes regardless, and the settings row is hidden there rather than shown
  doing nothing.

### The offline sync queue stopped growing forever
- Upstream's cross-profile fix routes every watch-state write through a pending-mutation queue,
  which is only drained by a remote sync. With no account connected nothing drains it, so it grew
  one entry per watched item for the life of the install — and each queue write re-parsed and
  re-serialised the whole thing. It now keeps the newest 500 entries, which are the ones a first
  sync would need.

### Subtitle headers stay on the stream's own host
- The new cross-domain subtitle fix forwards `Cookie` and `Authorization` from the stream to
  subtitle hosts it reads as the same domain, but it decided that by comparing the last two
  labels of the hostname — which makes every `*.co.uk` host a sibling and would hand a debrid
  token to an unrelated site. Only the stream's own host and its subdomains qualify now.

### Synced with upstream NuvioTV (0.9.0-beta)
- [upstream] Watch state no longer leaks between profiles: progress and watched items are queued,
  pushed and pulled per profile, and a profile switch mid-playback can no longer file the session
  under the wrong one. @tapframe
- [upstream] Non-faststart MP4s (a trailing `moov`) start faster and hold less: the atom is cached
  and replayed from RAM instead of re-read from the end of the file, and the download chunks it
  overlaps are released once it is parsed. @halibiram
- [upstream] Home rows no longer rescan item identities on every recomposition — the identities are
  built once with the rest of the row data, off the main thread. @tapframe
- [upstream] Posters can be decoded at half the bytes (RGB565), switchable in Advanced settings, and
  a stale poster now stays in the memory cache so a refresh crossfades instead of blinking.
  @tapframe @skoruppa
- [upstream] Modern menu: the pill collapses on request and re-expands when you move to a different
  root route, the blur behind the sidebar renders correctly on the other screens at a cheaper input
  scale, focus colour lands on the first press, and Profile → down navigation works.
  @skoruppa @halibiram
- [upstream] Recent searches can be deleted one at a time, focus survives the deletion, and the
  keyboard suggestion bar keeps titles that actually match what you typed. @Laskco @ieno
- [upstream] Subtitles: ASS/SSA tracks take your styling where the renderer supports it and ignore it
  under Libass rather than fighting it, sidecar cues are ordered before they are rendered, stream and
  plugin WebVTT cues honour the position style, and a cross-domain subtitle host no longer answers
  403. @halibiram @ieno @ayruki
- [upstream] An opt-in software-decoding fallback for H.264 Hi10P, grouped under MPV decoding.
  @Laskco
- [upstream] External players on Zidoo hardware report progress again: the device is no longer
  treated as the player, and its REST monitor stays on only as a fallback for its built-in one.
  @Laskco
- [upstream] Post-play no longer draws subtitles over itself and no longer races itself into the
  wrong next episode. @skoruppa
- [upstream] Continue watching hides unreleased videos that have no release date. @DeclanSC
- [upstream] Crash fixes: a corrupt player preference falls back to defaults instead of throwing, a
  drawer route missing from the nav graph is logged instead of fatal, a live stream's buffered
  percentage can no longer overflow inside the media session, and the Leanback feature check is
  guarded. @skoruppa
- [upstream] Translations: Italian, Slovak, Polish, Greek, Spanish (LatAm) and Vietnamese.
  @DanieleKun @mmsw91 @skoruppa @nosvasedis @omavel @blueocean2308

## v1.4.4-lite — 2026-09-02

### High-bitrate 4K no longer stalls every few minutes
- Lite held the playback buffer to 48 MB on every device, however much memory it had.
  On a high-bitrate 4K file that is roughly five seconds of video — too thin to absorb
  any dip in the connection, so playback ran smoothly, stalled, refilled and stalled
  again. Devices with normal memory now buffer the way the standard NuvioTV build does.
- The 48 MB limit was written for 2GB boxes and still applies there, but it now follows
  the device's real memory budget instead of a flat number, so those boxes hold at least
  15 seconds of video rather than five.

### Synced with upstream NuvioTV (0.8.12-beta)
- No upstream changes in this release — a Lite-only patch on the same 0.8.12-beta base as
  v1.4.3-lite.

## v1.4.3-lite — 2026-09-01

### Synced with upstream NuvioTV (0.8.12-beta)
- [upstream] The in-app updater has stable and beta channels, picked in About settings. The
  channel starts on the one that matches the installed build, and the download progress
  follows the theme gradient. @tapframe
- [upstream] A profile's whole TV setup can be copied onto another profile, optionally
  including provider credentials. @tapframe
- [upstream] The playback stats HUD no longer opens by itself when playback starts: the
  Advanced setting only makes the button available in stream info, and whether the HUD is
  showing is remembered separately across sessions. Its memory reading now shows the player's
  off-heap use against the calculated buffer target, amber past the safe limit and red past
  the warning limit. @halibiram @ram130
- [upstream] Subtitles carried by the stream itself are offered alongside the addon ones, and
  a track labelled with a full language name ("Portuguese", "Spanish", …) is matched to its
  language rather than shown as a raw label. @halibiram
- [upstream] Translated subtitles no longer come back as mojibake: the double-encoding repair
  is confined to the Hebrew case it was written for instead of firing on any Latin-1-looking
  text. @Rasimsson
- [upstream] mpv no longer sits on the last frame of a finished video. @skoruppa
- [upstream] An HLS rendition whose segments 404 is dropped so playback continues on another
  one, rather than failing the stream. @joaotolovi
- [upstream] Addons: an addon whose manifest cannot be fetched stays visible — and removable —
  in the addon manager instead of vanishing from the list; the manifest cache is honoured on
  the stream path, so querying streams no longer fires an unconditional manifest request per
  addon; a failed refresh no longer re-runs on every addon change; and one repository instance
  now serves the whole app. @ieno
- [upstream] Home: metadata enrichment is retried after a failed fetch instead of being
  written off for the session, enrichment reaches the rows the classic layout actually
  renders, and the failed-enrichment set is bounded. @ieno
- [upstream] Home rows key their cards by item identity, with the focused placeholder card
  lent a positional key so focus survives real data arriving. @Telkaoss
- [upstream] Skip-intro resolves anime ids through Simkl; the ARM service it replaces is gone.
  @skoruppa
- [upstream] A cancelled trailer lookup is no longer cached as "no trailer". @kayochiaradia
- [upstream] An unknown runtime no longer renders as "0m", and the MediaSession placeholder
  item that always threw is gone. @kayochiaradia
- [upstream] Player strings follow the app language rather than the system one, and addon
  certifications are read in the local form when the addon provides one.
  @kayochiaradia @tapframe
- [upstream] The classic home hero backdrop no longer leaks between screens, folders follow
  home in the classic layout, the Edit Profile menu no longer shows through the gradient, and
  the audio-language picker explains its "Original" option. @skoruppa
- [upstream] Translations: Serbian (Latin) added, plus Polish, Vietnamese and other string
  updates. @Alanon202 @skoruppa @blueocean2308 @mmsw91
- Upstream's new update channels parse the version as semver, and every Lite version and tag
  carries a `-lite` suffix — which reads as a prerelease identifier. That marked every Lite
  release a prerelease, so picking the stable channel would have left the device with no
  eligible update, ever. The edition marker is stripped before the version is parsed.
- Upstream's alias table for full language names is missing Portuguese and Spanish, so
  subtitles labelled with either were shown as `PORTUGUESE`/`SPANISH` and never matched a
  pt/es preference. Both added, and the lookup no longer re-sorts the table and recompiles a
  regex on every call — it runs per subtitle and per audio track, and an addon can answer with
  hundreds.
- Upstream's image revalidation now drops the disk copy on any 200 response. A host that sends
  no ETag or Last-Modified can only answer 200, so every stale image from such a host was
  re-downloaded once per cooldown instead of being read from disk. The disk copy is dropped
  only when the request actually carried a validator, and the cooldown map — one entry per
  image for the life of the process — is bounded.
- The Simkl id caches that replaced ARM are capped like the ones beside them, and the redirect
  probe reuses one derived HTTP client instead of building one per lookup.
- The stats HUD reads total RAM from the cached device tier rather than querying
  ActivityManager, which it would otherwise do twice a second while showing.

## v1.4.2-lite — 2026-08-30

### Synced with upstream NuvioTV (0.8.11-beta)
- [upstream] A playback stats overlay: resolution, codecs, bitrates, dropped frames, buffer
  ahead and an average network reading, behind a toggle in Advanced settings and reachable
  from the stream info screen once it is on. The setting stays on the device rather than
  syncing across them. @ram130
- [upstream] The launcher icon and banner can be changed from Appearance settings — five
  alternates beside the original. @tapframe
- [upstream] Signing in accepts a six-character code as well as the QR, so a phone that
  cannot scan the screen still works. @tapframe
- [upstream] Movies get their own post-play threshold: the recommendation card is timed as a
  percentage of the film rather than borrowing the next-episode rules, and it no longer arms
  while an auto-play next episode is already queued. @tapframe @skoruppa
- [upstream] Seasons can be switched from the episode card itself. @haveAnIssue
- [upstream] Player accents follow member gradients. @tapframe
- [upstream] Settings navigation reworked: Back returns to the category rail before leaving
  settings, opening a category lands on its first option, entering a row of options starts on
  the first one, the debrid options enter on a row that can take focus, the rail restores
  focus to the item it was left on, and returning from a category's own screen comes back to
  where settings was. @ieno
- [upstream] Watch-progress sync: the push sync point is kept per profile, advancing it is
  atomic and durable, and it no longer deletes progress that was saved while the push was in
  flight. @ieno
- [upstream] Home focus and scroll survive navigating away and back — continue watching keeps
  both, the grid row restores to a card that is actually visible, the scroll-to-start trigger
  is consumed after use, and focus is no longer lost when placeholders become real data.
  @ieno @skoruppa
- [upstream] Back navigation on home and collection screens: Back walks the row to its first
  card before opening the sidebar, the player OSD closes on one press, the post-play trailer
  keeps Back on the overlay, and a second Back at the top level closes the process.
  @skoruppa @halibiram
- [upstream] The home placeholder shimmer stops once the rows have loaded, and the focus
  marquee comes to rest instead of scrolling forever. @kayochiaradia
- [upstream] Gradient overlays composite offscreen, so a trailer playing behind one no longer
  stutters. @skoruppa
- [upstream] TMDB falls back to English when a detail or collection title comes back in CJK
  script for a language that does not use it. @halibiram
- [upstream] IPTV DASH streams send an Android User-Agent and stop coming back 403.
  @halibiram
- [upstream] Optical AC-3, HTTP/2 and the parallel chunk size stay device-local instead of
  syncing to every device on the account. @halibiram
- [upstream] Season tabs no longer stick after a visit to the ratings section, the fullscreen
  trailer player closes properly, and the addon input field no longer traps input.
  @skoruppa @haveAnIssue
- [upstream] Stripping SDH also strips speaker-change markers. Phantom
- [upstream] Translations: Hebrew added, Greek brought to parity, plus Slovak, Polish,
  Brazilian Portuguese and Vietnamese updates. @haveAnIssue @nosvasedis @mmsw91 @skoruppa
  @blueocean2308 @danilopagotto82
- Upstream's shared row shimmer only stopped once every row in the list had loaded. Its new
  gate — keyed on the rows actually on screen — is taken here instead of this edition's own,
  so the animation stops while rows below the fold are still filling in.
- Relocating the focused home card now compares payload identity instead of the composable
  key, which means building a string for every item of every row. That happens during
  composition rather than in an effect, so it ran on every recomposition of the home screen;
  rows whose items have not changed now reuse the identities from the last pass.
- Upstream's TMDB collection cache grew back into an unbounded map when its value type
  changed. It stays capped at 48 entries here.
- The playback stats overlay costs nothing while it is off: it is composed only when the
  setting is on, and its one-second sampler lives inside it.

## v1.4.1-lite — 2026-08-27

### Synced with upstream NuvioTV (0.8.10-beta)
- [upstream] Post-play recommendations: when playback reaches the end, a full-screen card offers
  the next movie or series with its ratings and artwork. Four candidates can be paged through,
  already-watched titles are excluded, a series card routes to its details, and Back returns to
  the full player. New toggle in Playback settings, on by default. @tapframe @skoruppa @halibiram
- [upstream] The recommendation card no longer arms during a seek preview, keeps its focus while
  playback continues, and restores the detail screen behind it without a flash. @tapframe
  @halibiram
- [upstream] Home catalogs are re-requested on the way back to Home when the last load is over 15
  minutes old, and each result is merged into the row already on screen so a focused row never
  moves under the D-pad. The addon refresh button refreshes the catalogs too. @Telkaoss
- [upstream] The subtitle sync slider reaches 180 seconds. @uHleaf
- [upstream] Simkl no longer treats a null `anime_type` as a non-null string. @skoruppa
- [upstream] Detail screen internals split out: synopsis, the MDBList ratings row and the manual
  play override dialog are their own components now. @tapframe
- [upstream] Translations: Slovak typos and new entries, Polish and Vietnamese strings.
  @mmsw91 @blueocean2308 @skoruppa
- [upstream] Live channels are timed as a watch clock instead of a VOD timeline, the
  next-episode overlay no longer arms on them, and a Media3 buffered-percentage overflow no
  longer crashes live IPTV playback. @halibiram
- [upstream] The selected source is restored after playback instead of resetting. @liongalahad
- [upstream] Subtitles no longer crash on duplicate cue keys, and charset detection is fixed for
  Western European and legacy single-byte subtitles. @halibiram @Rasimsson
- [upstream] Chinese subtitles pick Traditional or Simplified from the language tag rather than
  guessing when the tag says which. @Rasimsson
- [upstream] Playback speed is remembered per show. Phantom
- [upstream] The episode description always updates when switching episodes instead of keeping a
  stale one. @skoruppa
- [upstream] Hiding the parental guide no longer counts as user interaction, so the controls
  don't stay up. @uHleaf
- [upstream] Episode options overlay: appearance options, and less gradient banding.
  @tapframe @skoruppa
- [upstream] Long cast biographies expand from the portrait. @tapframe
- [upstream] TMDB falls back to English/Romaji cast and crew names when it returns native script,
  including filmography and network browse titles. @halibiram
- [upstream] Library: focus returns to the selected mode, search no longer jitters or traps
  focus, catalogs are translated when adding titles, and anime type is respected when adding to
  Simkl. @liongalahad @YLaskco @skoruppa
- [upstream] Search: the discover catalog selection persists, live search no longer wipes the
  keyboard suggestion strip, and the keyboard hides when it should. @tapframe @ieno @uHleaf
- [upstream] Discovery respects landscape posters, and poster corner radius is respected
  everywhere. @skoruppa
- [upstream] The launcher's Continue Watching card opens the right title when the app resumes
  from background, and content language is forwarded from Continue Watching. @skoruppa
- [upstream] Scrolling titles rest and scroll from their own script's side rather than the UI
  locale's, so focusing a card no longer makes the title jump. @haveAnIssue
- [upstream] System font scale is clamped so large-text devices don't break layouts. @uHleaf
- [upstream] Settings pill offsets are absolute, so an RTL locale doesn't mirror them. @uHleaf
- [upstream] 304 and redirect responses are no longer marked no-store, so the HTTP cache works as
  intended. @Telkaoss
- [upstream] Translations updated: Hebrew, Spanish (LatAm), Greek parity, Vietnamese, Portuguese
  QR wording, and missing genre strings. @haveAnIssue @Omavel @nosvasedis @blueocean2308
  Diogo Santos
- Upstream turned RGB565 poster decoding off for image quality; this edition keeps it on for
  low-RAM devices only, where halved poster bytes still matter, and takes the quality win
  everywhere else.
- Upstream's new subtitle mojibake heuristic ran a regex compile and two list allocations per
  dialogue line on this edition's fast path. It now bails before that on any line that can't
  contain the mojibake it looks for.
- Post-play trailers stay off here, as every other in-app trailer does — the card shows its
  artwork instead, and the trailer player is never created.
- Upstream moved the hero runtime parser into a shared `parseRuntimeMinutes` and lost the hoisted
  regexes on the way, recompiling two patterns per call on a path that runs per hero item and per
  card recomposition. They are hoisted again.
- Post-play resolved all four candidates up front — an addon meta fetch, a TMDB id lookup, an
  enrichment call, ratings and a trailer lookup each — all landing while the video pipeline is
  still up. Low-RAM devices now resolve only the card on screen and page the rest in on demand.
  The home refresh above needed nothing: it already goes through this edition's low-RAM catalog
  concurrency limit.

## v1.4.0-lite — 2026-08-25

### Synced with upstream NuvioTV (post-0.8.7-beta)
- [upstream] MP4s with the moov atom at the end now play on the default path instead of
  failing: the session owns its chunks, the playhead and tail chunks survive scatter seeks,
  and prefetch waits for the current chunk before fanning out the next ones. @halibiram
- [upstream] Hosts that answer 429 or 503 are backed off adaptively instead of being
  hammered, and parallel depth recovers on its own once they stop rate-limiting.
- [upstream] Parallel chunk size is hard-capped at 16 MB on low-RAM devices, performance
  mode included.
- [upstream] Classic home: an immersive hero backdrop, less jank moving between rows, focus
  that lands where it should, a normalised backdrop colour space, and no gradient work when
  the gradient is switched off. @tapframe
- [upstream] Episode options overlay shows the episode still behind it, blurred for
  unwatched episodes, and no longer stutters as it opens. @halibiram @skoruppa
- [upstream] Unwatched episode thumbnails blur consistently wherever they appear. @tapframe
- [upstream] Per-episode ratings are read from addon metadata, and addon ratings survive a
  ratings-repository failure instead of vanishing. @6ip
- [upstream] Addon types: `tv` is treated as `series`, and addons that cannot serve the
  requested type are no longer picked. @ieno
- [upstream] Right-to-left fixes: overall layout, focus landing on the first episode in the
  Ratings tab grid, left-to-right subtitle preview lines in the Sync Line dialog, and
  tidied Hebrew strings. @haveAnIssue
- [upstream] Albanian is now available. Rinor Ajeti
- [upstream] Spanish and Spanish (LatAm) translations updated. @Omavel
- [upstream] The player's loading overlay sits where StreamScreen's does. @halibiram
- Upstream's new 16 MB chunk cap and per-session chunk ceiling read this edition's
  physical-RAM tier, so they bind on 2GB boxes that report a full-size heap. Performance
  mode on those devices keeps the budget-aware chunk limit, which is the tighter of the two.
- Lite keeps its own launcher name on Albanian devices.

### Synced with upstream NuvioTV (0.8.8-beta)
- [upstream] Backend requests now honor server backpressure: 429/503 responses are retried
  once with the server's Retry-After delay (idempotent reads only), and a shared coordinator
  serialises the cooldown. @tapframe
- [upstream] Sync traffic cut across the board — unchanged addon/plugin writes are skipped,
  duplicate profile pulls suppressed, avatar-catalog refreshes throttled, terminal progress
  writes deduplicated, provider credentials seeded only when missing remotely, legacy catalog
  reads dropped, and foreground polling reduced. @tapframe
- [upstream] Member assets now restore from cache instantly instead of blanking on open.
  @tapframe
- [upstream] TMDB id lookups are cached per media type, so a movie and a series sharing an
  IMDB id no longer collide (#3057). @skoruppa
- [upstream] Stream-sources panel focus overhauled: chip filters and the stream list share
  one focus model, chips stay mounted while fetching, and focus no longer escapes the modal
  on tab switch or gets trapped on the refresh button. @Rasimsson @skoruppa
- [upstream] Playback and pause state survive a Bluetooth audio-route change. @halibiram
- [upstream] Next Up no longer offers unaired or unavailable episodes. Ramon
- [upstream] Anime films are classified as movies more reliably on the single-addon meta and
  playback paths. @skoruppa @ieno
- [upstream] Trailers follow the TMDB language setting and default audio track.
- [upstream] Assorted fixes: genre metadata no longer overflows the details view (YLaskco),
  the home-hero rating divider shows again (liongalahad), the pause overlay stays hidden
  while adjusting subtitles, and search returns focus to the sidebar (#3095, @skoruppa).
- [upstream] Localization: 467 Arabic strings (Basem), missing Turkish (@halibiram) and
  Polish (@skoruppa) strings, Indonesian no longer mislabelled Melayu, and missing Trakt
  genre labels localized (#2509, supergera13).
- Both TMDB caches kept the fork's 128-entry LRU bound rather than growing unbounded, and
  the Supabase client keeps the fork's non-blocking startup while gaining upstream's retry
  plumbing. The Simkl anime-movie check keeps resolving ids once per snapshot.

## v1.3.0-lite — 2026-08-21

### Memory ceilings now hold
- Performance mode could ask a 2GB box for ~2.1GB of download buffers. Low-RAM devices keep
  the budget caps; roomier boxes keep the raised ceilings.
- Subtitle search no longer fires one request per addon at once: 3 at a time on low-RAM, 8
  elsewhere.
- Artwork lookups for large film collections are capped the same way.

### Low-RAM hardware is classified correctly
- An unread or unreported memory tier used to read as high-end. It now errs low.
- Physical RAM is read in one place, with a /proc/meminfo fallback.

### Memory cuts follow the hardware
- Six limits that keyed on "is this Lite" now apply to any low-RAM device, so a standard
  build on a 2GB box gets them too.
- Nothing changes for Lite. Standard builds on 2-2.5GB get a smaller poster cache.

### Less work in the background
- Release builds no longer run a per-frame callback that only logged.
- Lite no longer does crash-reporter bookkeeping on every request.

### Trakt points somewhere useful
- The notice names the missing Trakt API key and links the Sync Bridge at
  nuvio.wiki/tools#sync-bridge.

### Launcher artwork
- Refreshed the Lite Android TV banner.

### Synced with upstream NuvioTV (0.8.7-beta)
- [upstream] Simkl: anime films are tracked as films, not held back for an episode number.
  @skoruppa
- [upstream] Removing an addon now asks for confirmation. @tapframe
- [upstream] Brazilian Portuguese translations updated. @danilopagotto82
- [upstream] Garbled subtitles are repaired: mojibake is sanitized, legacy codepages are
  detected from the track language, and double-encoded UTF-8 is fixed. @Rasimsson
- [upstream] Addon subtitles now route to a sidecar and are transcoded for mpv and external
  players. @Rasimsson
- Two upstream hot paths trimmed: the anime-film lookup rescanned the whole Simkl library
  per playback session, and subtitle normalisation re-encoded every ASS line. Both avoid
  that work now.

## v1.2.1-lite — 2026-08-21

### Simkl runs on this edition's own keys
- Simkl now runs on the Lite edition's own API credentials, so linking a Simkl
  account works again.
- Trakt stays gated with a clear notice. Will be fixed once api keys are sorted.

### Updates are checked before they install
- Update APKs are verified against the installed signing certificate first, and a
  mismatched download is discarded instead of being handed to the installer.

### Its own identity on the launcher
- Lite carries its own Android TV banner, so it is tellable apart from a standard
  Nuvio install sitting next to it on the launcher home row.

## v1.2.0-lite — 2026-08-21

### Auto frame rate is back, as a choice
- The auto-frame-rate section returns to Playback settings. v1.1.1 hid it because the
  probe was stripped from the build; the probe now ships and is simply off by default.
- Leaving it off costs nothing. Turning it on runs a native FFmpeg probe before playback
  starts, so enable it only if your box has the headroom.

### Synced with upstream NuvioTV (0.8.7-beta)
- Subtitle delay overlay: fixed D-pad navigation and the delay sign reordering on
  right-to-left layouts.
- Hungarian translations brought back to parity with the base strings.
- Upstream's Continue Watching launcher deeplinks landed but do not apply to Lite, which
  does not ship launcher-channel sync.

## v1.1.1-lite — 2026-08-20

### Settings match what the edition ships
- The P2P, crash-report, trailer and auto-frame-rate toggles no longer appear in Lite.
  None of those features are compiled into this build, so the switches did nothing.
- Picking a P2P/torrent stream now says up front that it is unavailable, instead of
  opening the player and failing part-way through the loading overlay.

## v1.1.0-lite — 2026-08-20

### Leaner image pipeline
- Lite skips the new stale-while-revalidate poster cache: no background revalidation
  network traffic and no growing per-URL tracking maps on low-RAM boxes. Posters still
  refresh on normal cache expiry.
- Each visible poster no longer parks a background watcher coroutine that Lite never uses.

### Synced with upstream NuvioTV
- Redesigned episode options overlay on the details screen.
- Steadier subtitles: hardened SDH filtering aligned with the MPV player.
- Bluetooth audio: playback keeps running across headphone/route changes, with audio delay
  applied in place.
- The library now remembers your Movies/Shows type selection.
- Configurable rating visibility, plus new theme and profile personalization options.
- Sharper profile background gradients (fixed banding on full-screen backgrounds).
- Assorted profile, playback, and settings refinements.

## v1.0.2-lite — 2026-08-19

### Faster, smoother home
- Catalog rows are cached in memory with in-flight request de-duplication, so returning
  to the home screen no longer re-fetches every row and concurrent identical requests
  collapse to a single call.
- Stable list keys across the home, detail, and folder grids, so rows keep their position
  and focus when data refreshes instead of remounting.
- Removed per-frame recomposition on the comments, library, and detail screens (remembered
  item callbacks; `derivedStateOf` for scroll-driven reads).
- The hero logo decodes at its on-screen size rather than full resolution, and no longer
  re-decodes while it animates.

### Synced with upstream NuvioTV
- Embedded subtitle styling, and fixes for overlapping/merged subtitle cues.
- Cloud library: playback progress preserved, and playback routing + auto-next restored.
- Continue Watching: correct "aired" state when reusing enrichment overlays; poster art
  kept when episode thumbnails are off.
- Streams: a source "refresh" action, steadier result focus, and no result flashing on
  return from the player.
- Turkish translations completed, plus assorted player stability fixes.

## v1.0.1-lite — 2026-08-17

### Faster cold start
- Startup no longer validates the saved session against the server before drawing
  anything. The app now renders immediately from the saved session and validates in the
  background, signing you out only if the session has actually expired. Previously every
  screen waited on that network round trip, stalling launch on a slow or unreachable
  connection.

## v1.0.0-lite — 2026-08-17

First published release. A build of NuvioTV tuned for the lowest practical RAM
footprint on 2 GB Android TV hardware, where the OS and launcher already claim a
large share of memory. It preserves the core experience — browse content, pick a
source, reliable playback — and drops heavier features to stay alive under memory
pressure.

Torrent streaming (the 41 MB `libtorrserver.so`), the JS addon runtime, in-app
trailers, auto-frame-rate probing, and launcher-channel sync are all removed.
Crash reporting is off. In-app OTA updates are kept, so this build updates itself
from GitHub Releases.

### Installs alongside the standard build
- Package is now `com.nuvio.tv.lite` (was `com.nuvio.tv`) and the app is named
  **Nuvio Lite**, so it installs next to a standard NuvioTV install instead of
  replacing it. Both can be kept and compared on the same device. All provider
  authorities derive from the package, so nothing collides.
- Because the package changed, this does not upgrade an earlier side-loaded Lite
  build — it installs as a separate app. Remove the old one manually if you don't
  want both. Updates from this release onward install over themselves normally.
- Known consequence: with both apps installed, both register the `nuvio://` link
  scheme, so Android may ask which app to use when returning from a provider login.

### Lower memory ceilings
- Device memory tier is now decided by physical RAM (`ActivityManager.isLowRamDevice`
  plus a 2.5 GB cut) instead of heap size. `largeHeap` reports the same ~512 MB heap
  on a 2 GB box as on an 8 GB one, so heap size could not tell them apart and a 2 GB
  device was being treated as high-RAM.
- Low-RAM devices get a hard 250 MB ceiling on combined playback buffer and parallel
  chunk allocations once the tuned buffer path is in use (performance mode or custom
  buffers). Previously the heap ratio alone allowed roughly 435 MB on a 2 GB device,
  which the kernel low-memory killer reclaims before any `OutOfMemoryError` is thrown.
  The stock buffer path was already conservative at 100 MB with no back buffer.
- Image cache tiering and the playback budget now read the same device tier, so they
  can no longer disagree about what class of device they are running on.

### Fewer simultaneous source requests
- Addon stream lookups are now bounded (3 concurrent on low-RAM devices, 8 elsewhere).
  Previously every configured stream addon was queried at once with no limit, holding
  every response body and parsed stream list in memory simultaneously — the cause of
  crashes on 2 GB devices for users with many sources installed.

### Faster startup (main thread unblocked)
- Removed the `runBlocking` that built the Supabase/Ktor client on the main thread
  at launch (the builder is synchronous; the wrapper only hopped threads).
- Removed the blocking DataStore read in Sentry init; the existing collector already
  delivers the first value off the main thread.
- Dropped the redundant eager `StartupSyncService` field from the Application so its
  19-dependency graph no longer builds in the earliest, most latency-sensitive window.

### Snappier UI
- Navigation transitions cut from 350 ms to 180 ms across every screen enter/exit —
  the whole app feels more responsive on each open and back.
- Live-search debounce reduced from 350 ms to 250 ms so results settle sooner.
- Home startup safety timeout cut from 5 s to 2.5 s so a slow/clean-cache launch
  shows available content sooner instead of holding a full-screen spinner.
- Loading placeholders and skeletons hold a static gradient instead of animating.
  They previously ran a frame callback for the whole duration of a catalog load,
  competing with that load for a low-end CPU.

### Less memory
- Hardware bitmaps are disabled so RGB_565 actually takes effect, roughly halving
  poster-cache bytes (hardware bitmaps are always RGBA_8888).
- Continue-Watching cards build their overlay gradient once per size instead of every
  frame during scroll (`drawWithCache`).
- Poster/folder cards remember their scrim gradient brushes instead of reallocating
  them on every focus change.

### Fixed
- Subtitle auto-sync downloads no longer fail to build against OkHttp 4, where
  `Response.body` is nullable. A null body is now treated as empty content.
- Release-info year parsing no longer recompiles its regex for every catalog item on
  each home load; six call sites share two cached patterns.
