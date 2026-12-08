# keila-arm

ARM64 builds of [Keila](https://github.com/pentacent/keila) (AGPL-3.0), which publishes x86 images only.
The source is the official release, unmodified.

**Upgrade:** put the new release number in `VERSION` and push. When the build finishes, change the image tag
where Keila runs: `ghcr.io/readtedium/keila-arm:<version>`.
