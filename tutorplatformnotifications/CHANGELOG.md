# Changelog

## [21.0.1.1] - 2026-12-04

### Bug Fixes

- Add an Ulmo image-build patch increasing `Notification.content_url` from 200 to 2048 characters, with the matching Django migration, to address ORA grade notification failures caused by long assessment URLs.
- Make patch application repeatable and fail the image build when the patch cannot be applied to the platform source.

### Documentation

- Document deployment, migration, development mount, and upgrade requirements in [URL_LENGTH_FIX.rst](URL_LENGTH_FIX.rst).

### Upgrade Notes

- Rebuild the Open edX image and apply the notification migration for the database change to take effect.
- Account for development bind mounts, which override the patched image source.
