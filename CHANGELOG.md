# Changelog

All notable changes to this image are documented in this file.
Maintainer: **Daniel G. Cosenza from FNX Labs**.

<!-- changelog:auto -->

## [1.20.0] — 2026-11-29

### Automated Daily Build
- Verified components: RetroArch `1.20.0`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (86 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/retroarch@sha256:07f30d9ca52a4235c2f3578ad85aecc13bfd9c574a81c9cc9863a5ed9565279d` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [1.20.0] — 2026-11-28

### Automated Daily Build
- Verified components: RetroArch `1.20.0`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (86 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/retroarch@sha256:da3907cd326f25f43ec1f9867be2981de52d9ea715a8a2cf3f809b2a8172df7a` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [1.20.0] — 2026-11-28

### Added
- Initial hardened multi-arch (`linux/amd64`, `linux/arm64`) Debian 13 (`trixie-slim`) RetroArch `1.20.0` web desktop image with TigerVNC, Openbox, static noVNC `1.7.0`, NGINX HTTP/HTTPS proxy, live `HEALTHCHECK`, Cosign OIDC signing, SPDX/CycloneDX SBOMs, and SLSA Build L3 provenance.
