# Security policy

## Supported versions
Only the latest release of Rangedrill receives security fixes. The app checks for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/PierSocialAwaken/poker-rangedrill/security/advisories/new).
Include the version, OS, steps to reproduce and, if possible, the chart file that triggers the problem.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
Rangedrill opens chart files that users import from elsewhere. These areas matter most:
- Crafted .csv or .json chart files that crash the importer or make it write outside Rangedrill's data folder.
- Anything that lets another program or a web page read or change the local progress file.
- The updater: anything that could install an unsigned or tampered build.

## What Rangedrill does not do
It has no account system, sends no telemetry and uploads nothing. It uses no poker-room data: it does not read hand histories, a poker client, a table or the screen. The study lock only compares the names of running programs with a short built-in list. The only automatic network request is the update check.
