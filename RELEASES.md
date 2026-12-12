# Releases

The latest portable build is always on the [latest release page](https://github.com/ValorsHub/ValorFN-HUB/releases/latest).

## One release at a time

ValorFN HUB keeps only the newest release. When a release is published, the
workflow in `.github/workflows/prune-releases.yml` deletes every older release
and its tag. Users always get the current build from the latest link.

## Publish a new build

1. Set the new version in `package.json`.
2. Run the checks and the build on this PC:

   ```bash
   npm run build
   npx electron-builder --win portable --config.directories.output=build-release --publish never
   ```

3. Make a source zip of the project. Leave out `node_modules`, `dist`,
   `release`, `build-release`, `.env` and `.git`. The zip must contain
   `package.json` at its root. The source zip is the full source; the
   repository holds the release workflows and docs.
4. Create a GitHub release with a tag such as `v1.4.1`.
5. Attach the source zip to the release. Its name must end in `-source.zip`.
6. Publish the release.

The `attach-assets.yml` workflow then downloads the source zip, checks that its
`package.json` version matches the tag, builds the portable exe and attaches the
exe and the source zip to the release. The cleanup workflow removes older
releases and tags.

## Keys

Never put `.env` in a release. Each user supplies their own itemshop.gg and
fortnite-api.com keys next to the portable exe.
