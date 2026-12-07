# Changelog

## 1.1.5 - 2026-12-07

- Fixed: enrolment and unenrolment error messages gave a fatal error on Moodle 5.2 and 5.3, because Moodle removed the old print_error() function. They now show the intended message.
- Fixed: three of those messages were missing their wording and showed a raw key instead.
- Supported Moodle versions now set to 4.0 to 5.3.

