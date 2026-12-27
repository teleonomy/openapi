# Teleonomy OpenAPI

[openapi.yaml](openapi.yaml) describes the public Teleonomy REST API. Use the Git commit of a reviewed revision to pin a client build. The API version in the document identifies the HTTP interface. Multiple revisions can describe the same API version.

Download both files from the same revision and run `shasum -a 256 -c openapi.yaml.sha256`. To inspect changes, compare the two revisions with `oasdiff breaking old.yaml openapi.yaml --fail-on ERR`.

This document is generated. Submit API changes upstream. A pull request here updates the document and checksum together. CI validates the document and checks compatibility with the base revision. Each language client owns its own generation and release process.

Licensed under [Apache-2.0](LICENSE).

Function, Skill and Agent Config operations carry `x-teleonomy-stage: alpha`. Availability
depends on deployment configuration.
