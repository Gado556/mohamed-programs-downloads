# Mohamed El-Naggar — Program Downloads

Official Windows installers for Mohamed El-Naggar's programs, published as
GitHub Release assets so client programs can download internal updates
without storing large installer files on the program servers.

Each program has its own release tag (for example `sanater-v1.7.16`).
Program servers keep only program data and the small update manifest
(`version.json`), which points to the installer asset here and carries its
SHA-256 checksum. Client programs verify the checksum before installing.
