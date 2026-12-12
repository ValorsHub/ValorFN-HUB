# Releases

The latest portable build is always on the [latest release page](https://github.com/ValorsHub/ValorFN-HUB/releases/latest).

## One release at a time

ValorFN HUB keeps only the newest release. When a release is published, the
workflow in `.github/workflows/prune-releases.yml` deletes every older release
and its tag. Users always get the current build from the latest link.

## Publish a new build

1. Set the new version in `package.json`.
2. Run the checks and the build:

   ```bash
   npm run build
   npx electron-builder --win portable --config.directories.output=build-release
   ```

3. Copy the new file from `build-release/` to `release/` on this PC.
4. Create a GitHub release with a tag such as `v1.4.1`.
5. Upload `ValorFN-HUB-<version>.exe` to the release. Upload the source zip too
   when you want to publish one.
6. Publish the release.

The cleanup workflow runs after publishing and removes the older releases. The
new release stays as the latest download.

## Keys

Never put `.env` in a release. Each user supplies their own itemshop.gg and
fortnite-api.com keys next to the portable exe.
