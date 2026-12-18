# Eppo Javascript SDK

[![Test and lint SDK](https://github.com/Eppo-exp/js-client-sdk/actions/workflows/lint-test-sdk.yml/badge.svg)](https://github.com/Eppo-exp/js-client-sdk/actions/workflows/lint-test-sdk.yml)
[![](https://data.jsdelivr.com/v1/package/npm/@eppo/js-client-sdk/badge)](https://www.jsdelivr.com/package/npm/@eppo/js-client-sdk)

## Getting Started

Refer to our [SDK documentation](https://docs.geteppo.com/sdks/client-sdks/javascript) for how to install and use the SDK.

### Publishing Releases

When publishing releases, the following rules apply:

- **Standard Release**: 
  - Create a release with tag format `vX.Y.Z` (e.g., `v4.3.5`)
  - Keep "Set as latest release" checked
  - Package will be published to NPM with the `latest` tag

- **Pre-release**:
  - Create a release with tag format `vX.Y.Z-label.N` (e.g., `v4.3.5-alpha.1`)
  - Check the "Set as pre-release" option
  - Package will be published to NPM with the pre-release label as its tag (e.g., `alpha.1`)

**Note**: The release will not be published if:
- A pre-release is marked as "latest"
- A pre-release label is used without checking "Set as pre-release"

The publish workflow uses [npm trusted publishing](https://docs.npmjs.com/trusted-publishers) (OpenID Connect), so it needs no npm token.
The trusted publisher on npmjs.com must name the `Eppo-exp/js-client-sdk` repository and the `publish.yml` workflow, leave the environment blank, and allow `npm publish`.
If you rename either one, update that setting first. Also keep `repository.url` in `package.json` equal to this repository.
