# Can't boot anymore
Access to console isn't possible:

`Cannot open access to console, the root account is locked.`

Workaround:
* locate `cmdline.txt` on `/boot`
* add ad the end of the line: ` init=/bin/sh`