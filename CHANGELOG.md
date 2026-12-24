# 3.1.0 — 2026-12-24

- Read the title link and its text before falling back to the video link or image description. Leave missing card fields available for later loading.
- Requires `eaf-base-api>=5.1.0`.

# 3.0.0

Release 3.0.0

Update pagination handling, validation, and documentation.

Changes since 2.4.4:

```text
README.md            |  14 +++++++
 pyproject.toml       |   4 +-
 spankbang_api/api.py | 103 +++++++++++++++++++++++++++------------------------
 3 files changed, 70 insertions(+), 51 deletions(-)
```

# Changelog

## 2.4.4 — 2026-10-27

- Build independent search page URLs and preserve special characters in search terms.
- Use conservative default listing concurrency and standard navigation headers.
- Keep each RAW download URL paired with its resolution and support numeric and named quality choices.
- Select RAW mode when only a RAW configuration is supplied, and add the --raw CLI flag.
- Normalize bare, embed and play links and handle regional profile paths and statistics.
- Improve thumbnail, duration and stream-data parsing across the supported page layouts.
- Use the published `eaf-base-api>=4.2.5` dependency.

