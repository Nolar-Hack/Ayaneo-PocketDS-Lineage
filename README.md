# Ayaneo Pocket DS — LineageOS 24

- Builds: https://github.com/Nolar-Hack/Ayaneo-PocketDS-Lineage-Releases
- Discord (help, bugs, ideas, announcements): https://discord.gg/mG8xu7pA42

    ./build.sh --help        everything starts here

    Customization/   everything that is ours: device tree, patches, apps, tools, scripts, manifests
    src/             LineageOS (fetched by ./build.sh --sync, never edited by hand)
    Backup/          Original: the console as received (never written by a script)
    OTA/             Full / Incremental packages, and Work/ (Current, Compare) used to make them
    logs/            build, flash and OTA logs

See Customization/README.md for the details, and Customization/docs/USAGE.md to set up a new machine or VM, build and publish.
