 There are really two parts to the legacy reload behavior:
      1. MochiWeb’s reloader process periodically checks loaded BEAM files.
      2. ChicagoBoss development mode makes requests rescan and recompile application source through boss_load.

    For example, when a controller changes:

    source file changes
        ↓
    reloader notices changed BEAM files
        ↓
    development request runs boss_load
        ↓
    controller is recompiled/reloaded
        ↓
    routes are refreshed

  ## 1. Reuse the legacy mechanism vs. add a native watcher

  - Reusing the legacy mechanism is the smallest and safest option.

    It would make Rebar3’s development shell start the existing reloader process and enable:

    {boss, [
        {developing_app, myapp},
        {applications, [myapp]}
    ]}

    The existing code already knows how to:
      - find controllers, models, libraries, views, and init scripts;
      - compile them with ChicagoBoss’s special compiler pipeline;
      - preserve parameterized controllers;
      - refresh routes;
      - reload translations;
      - rerun initialization scripts;
      - apply the correct development-only behavior.

  - Advantages of reusing it:
      - highest compatibility with the working legacy application;
      - smallest production-code change;
      - lower risk for parameterized controllers and templates;
      - easier comparison against the old branch;
      - no new filesystem-watching dependency;
      - easier to keep development behavior separate from releases.

  - Limitations:
      - the old reloader is timer-based, not a modern OS filesystem watcher;
      - it checks roughly once per second;
      - it primarily handles already-loaded modules;
      - new files, deleted files, and compile failures may need additional handling;
      - it relies on ChicagoBoss’s existing development-mode logic rather than providing a clean Rebar3 abstraction.

  - A new native watcher would use filesystem events instead of polling.

    Conceptually:

    filesystem event
        ↓
    watcher identifies changed source
        ↓
    ChicagoBoss compiler recompiles it
        ↓
    code is loaded
        ↓
    routes/templates/translations are refreshed

  - Advantages of a new watcher:
      - more immediate reloads;
      - clearer handling of created, changed, and deleted files;
      - potentially better diagnostics;
      - a cleaner long-term design independent of MochiWeb’s old reloader.

  - Costs and risks:
      - it would need to reproduce many existing ChicagoBoss behaviors;
      - it must compile controllers and models through the legacy compatibility pipeline;
      - it must handle parse transforms and parameterized modules;
      - it must coordinate route, translation, view, and init-script reloads;
      - it may require another dependency with OTP 21 compatibility concerns;
      - platform behavior could differ between macOS, Linux, and Windows;
      - it would be much easier to accidentally make generated applications behave differently from the legacy application.

  - My recommendation is:
      - first restore the legacy behavior inside a development-only Rebar3 shell;
      - keep the reload interface isolated so a native watcher can replace it later;
      - only introduce a new watcher if polling performance or file-event behavior becomes a real problem.

