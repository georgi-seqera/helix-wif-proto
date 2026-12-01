# helix-wif-proto

Throwaway prototype artifacts for workload identity federation (WIF) in Seqera. They are published only so that a
test can fetch them without credentials. They are not a product, carry no support, and may be deleted at any time.

## Release assets

Each release carries, per architecture (`amd64`, `arm64`):

- `wif-agent-<arch>.tar.gz`: a container layer holding `/usr/local/bin/workload-agent` and
  `/usr/local/etc/ignite.yaml`;
- `wif-ignite-<arch>.json`: a Wave container-config manifest, the public fusion-ignite v1.0 manifest with that
  layer appended.

## Container images

- `ghcr.io/georgi-seqera/workload-agent:0.1.0-proto`: the agent binary alone (`FROM scratch`).
- `ghcr.io/georgi-seqera/nf-launcher-wif:j21-26.04.7-wif.1`: the public `nf-launcher:j21-26.04.7` image with the
  agent, a Nextflow plugin and a start script added.

This repository holds no source code.
