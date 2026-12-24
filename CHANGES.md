# Changes

## v0.1.4

- **Enable selected** and **Disable selected** now report only the tours they
  changed. Tours that were already enabled (or disabled) are no longer counted.
- **Edit filters** now reports only the tours it saved. Tours deleted in the
  meantime are no longer counted, and the count is 0 when no filter was ticked.
- Bulk import refuses a zip with more than 500 files and folders, or more than
  20 MB once unpacked, before unpacking it, and says why. Split a larger
  collection of tours into several zips.

## v0.1.3

- The plugin now has its own icon on the Plugins overview page.
- The bulk actions script reads the site address and session key through
  Moodle's standard JavaScript configuration module. The bulk actions work
  exactly as before.
- The plugin's listing in the camp registry now includes screenshots.
