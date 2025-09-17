
original perl tool from James B. Bowlin, while in debian 13 and maintained by Debian QA Group, still uses very old perl object notation,
produces long list of errors `Old package separator "'" deprecated at /usr/bin/linklint`

quick fix - replace old `Module'` notation with current `Module::`, added to debian/patches/debian.patch

other files from debian source `linklint (2.3.5-8) unstable; urgency=medium` leaved intact

