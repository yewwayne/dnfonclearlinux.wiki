### Swupd shows "Installed version: 1" after dnf install
Swupd detects current version by reading VERSION_ID from `/usr/lib/os-release`. Most likely dnf installed "filesystem" package that replaces VERSION_ID with 1.

Fix: `sed -i 's/^\(VERSION_ID=\).*/\1'$(</usr/share/clear/version)/ /usr/lib/os-release`
