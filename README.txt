EchoLazyTablet 3.27 - Echo Arena and Echo Combat matchmaking from your hand tablet (Echo VR, EchoVRCE)

What it does
  A PLAY tab, second on the hand tablet's tab bar (after SFX, below):
  * COMBAT and ARENA queue for a public Echo Combat or Echo Arena match (CANCEL SEARCH while
    searching, with a queue timer) and join it when one is found. F9 in Echo's window queues for Arena.
  * PRIVATE MATCH creates a private Echo Arena match on the game server with your lowest ping
    (EchoVRCE's matchmaker picks it), or on a server of your choice set in EchoLazyTablet.ini.
  * LOBBY takes you from a match back to the social lobby.
  * CLIP presses your clip recorder's hotkey (Medal, ShadowPlay, OBS...), so you can save a clip
    from inside VR. The first time you open PLAY, the tablet asks for that hotkey on a keyboard
    page (KEY, next to CLIP, opens it again; NO CLIP APP if you don't use one); it's kept as
    [clip] keys in EchoLazyTablet.ini.
    CLIP can press a second PC's hotkey too (it has to be running Echo with this plugin): [clip] send_to
    on this PC, [clip] listen=1 on the other (both PCs on the same network, UDP port 6733).
  * A stats box (tap to switch): hours played today, matches overall, players online.
  * LAST THROW: the speed of your last disc throw (m/s), read from Echo's API in a match (needs
    API access on in Echo's settings); -- until you've thrown.
  * GRAPHICS HIGH / LOW (a potato on its screen icon while LOW is on): LOW is "potato" graphics for more FPS (world textures 4 px, players,
    banners and cosmetics 128 px, no shadows, lowest effects, the background effects outside the
    arena and lobby hidden; your render resolution is left alone). Tap one, then restart Echo VR.
  * A clock on the PLAY page, with 12H and 24H buttons beside it (on the SFX page it's in the
    title strip). PLAY's status (READY, or the queue timer) is in the strip's top right corner.
  * Beside 12H / 24H: NO UPDATE (red dot), or DOWNLOAD Vx.y (green dot) when a newer EchoLazyTablet is
    on GitHub; tap the green one to open the latest release in your PC's browser (checked
    when Echo starts and every 6 hours).
  * Sound output back when Echo closes: set [audio] after_echo in EchoLazyTablet.ini to your speakers'
    name, and Windows switches back to them from the headset.
  * Joining or leaving fades the headset to black (after [fade] delay_ms).
  Hologram arms (new in 3.26): your chassis' arms become the loading screen's hologram arms, and a
  HOLO tab on the tablet sets them up:
  * A colour for BLUE TEAM, ORANGE TEAM and the LOBBY: tap anywhere on the colour field (or the grey
    bar), then fine-tune with < COLOUR / COLOUR >, DARKER / LIGHTER and PALER / BOLDER. HOLOGRAM
    BLUE puts the original colour back.
  * RAINBOW: the arms cycle round the colour wheel, at speed 1 to 5.
  * ARMS: SOLID, SEE-THROUGH, SOLID HANDS or CLEAR HANDS (just the hands). The tablet tries the new
    look straight away; if your arms don't change, restart Echo VR.
  The arms are built by the installer from your own copy of Echo VR (no game files are included).
  Uninstalling takes them out again.
  An SFX tab, first on the tab bar: eight buttons that each press a key you pick, for Voicemod and other
  soundboards. Bind a sound to a key in your soundboard, then tap an empty button (or EDIT, then a
  button) and pick the same key on the tablet, then type a name for it (or NO NAME). They're kept as
  [sounds] key1 to key8 and name1 to name8 in EchoLazyTablet.ini.
  In a public match, ARENA, COMBAT and PRIVATE MATCH wait until the match is over (no leaving your
  team mid-game); private matches and the lobby are fine.
  Needs Echo VR build 1683152886 and EchoLoader. On any other build it switches itself off and
  says so in plugins\EchoLazyTablet.log.

Installing (players)
  Close Echo VR, extract EchoLazyTabletInstaller.zip (right-click, Extract All; it doesn't run from
  inside the zip), run EchoLazyTabletInstaller.exe in the extracted folder. Its window (shown by Microsoft Edge, part of Windows;
  without Edge it opens in your browser) finds Echo (or use Change...), shows your tab bar as it will
  look, checks your setup, and offers Install / Repair / Uninstall.
  * No EchoLoader yet: the window offers "Get EchoLoader and install", which downloads EchoLoader
    from the EchoVRCE community update (files.echovr.de, each file checked against its SHA-256) into
    bin\win10, then installs EchoLazyTablet. A dbgcore.dll already there is kept as dbgcore.echoqueue-orig.dll.
  * nEVR (the NEVR launcher): nEVR won't start beside EchoLoader's dbgcore.dll ("dbgcore.dll hijack
    detected"). On a game running nEVR the installer renames that file to dbgcore.dll.legacy-<date>, puts
    EchoLazyTablet in nEVR's plugins folder (%LOCALAPPDATA%\nevr\echovr\plugins) and adds it to nEVR's
    config.yaml; Uninstall takes it out again. nEVR calls it an unverified file (it isn't signed by nEVR); it
    still loads.
  * Echo Mods: applying an Echo Mods profile switches off plugins the profile doesn't name, so the
    installer names EchoLazyTablet (on) in every Echo Mods profile. If Echo Mods rebuilds the lobby from an
    older snapshot, the window says so: run Repair afterwards.
  * Other tablet mods: EchoLazyTablet builds its tab on top of whatever is on the tablet. Every tab
    already there (stock or another mod's) is kept and spread evenly with SFX and PLAY first; their touch
    areas move with them. Up to 8 tabs fit.
  * If another mod's installer rewrites the tablet later, the PLAY tab disappears: run Repair.
  * EchoLazyTablet never changes the element counts of the tablet canvases other mods use to find the
    tablet (its own tab lives in one overlay of its own). Tested with Echo Arcade's real tablet
    data: Echo Arcade's root/tab bar stay exactly as its plugin expects.
  * Echo Arcade (and mods like it) only install onto a stock tablet: install them first, then
    EchoLazyTablet. Their uninstall puts their saved tablet back, which drops the PLAY tab: run
    Repair afterwards.
  * "Unknown error while loading the game" after updating EchoLazyTablet with another mod tool also
    installed: run this installer's Repair (3.22 and later put back the missing package file).
  * "Echo VR's data doesn't match package _N" (3.26 said "zstd decompressor error: Unknown frame
    descriptor"): that package file and the manifest come from different copies of the game, usually
    because another mod replaced one of them. Undo that mod, or put back the original manifests and
    packages folders, or reinstall Echo VR.
  * Uninstall puts back exactly what EchoLazyTablet replaced (stock data, or another mod's version)
    and keeps your settings.
  * Before each change the manifest is copied to manifests\48037dc70b0ecab2.echoqueue-backup.
  * Support: EchoLazyTabletInstaller.exe --scan "<game folder>" report.txt writes what it finds.
  Windows may need "Restart as administrator" if the game folder is not writable.

What it changes in the game folder
  bin\win10\plugins\EchoLazyTablet.dll, EchoLazyTablet.ini (settings, kept on uninstall), EchoLazyTablet.layout
  (where EchoLazyTablet's tablet elements are on this PC's tablet), and an EchoLazyTablet.dll entry in
  bin\win10\echoloader.json. In _data\...\win10: one package (packages\48037dc70b0ecab2_<n>), the
  manifest entries for the tablet root, tab bar, touch areas, the PLAY page and its icon, and
  manifests\48037dc70b0ecab2.echoqueue.json (what those entries pointed at before).
  GRAPHICS LOW: one more package of small textures, manifests\48037dc70b0ecab2.potato-high / .potato-low
  / .potato.json (the two manifests the buttons switch between) and plugins\EchoLazyTablet.graphics.ini
  (your graphics settings as they were, and the LOW ones); the buttons also set those in Echo's
  settings file (%LOCALAPPDATA%\rad\loneecho\settings_mp_v2.json). Uninstall takes them all out and
  puts your graphics settings back.
  The tab's art is drawn from the player's own copy of Echo's tablet art at install time; no
  game files ship with EchoLazyTablet.

Building
  build.cmd                    dist\EchoLazyTablet.dll (llvm-mingw)
  python installer\build.py    dist\EchoLazyTabletInstaller\ (the installer folder) and
                               dist\EchoLazyTabletInstaller.zip (PyInstaller; Python libraries in
                               installer\pydeps) and dist\THIRD_PARTY_NOTICES.txt
  python installer\tablet.py --game "<...>" --header src\generated\queue_tab.h
                               regenerates the PLAY page constants (rebuild the DLL after)
  installer\echodata.py        EchoLazyTablet's own reader/writer for Echo's manifest, packages,
                               canvases and component tables
  tools\legacy\                the first build/install scripts (need unlicensed third-party tools)

Credits: the tablet approach and addresses follow kotorvr/echo-arcade and Doom on EchoVR by babs- (https://github.com/nmdurkee/Doom-on-EchoVR).
MinHook (BSD-2) in vendor\minhook. The installer bundles Python, Tcl/Tk, Pillow, python-zstandard
and texture2ddecoder; licences in THIRD_PARTY_NOTICES.txt.
