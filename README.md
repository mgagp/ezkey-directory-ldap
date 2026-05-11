# Ezkey directory sync — LDAP (shell)

## Status

**Shell repository.** Mirrors the Microsoft AD storyline but anchored on **neutral LDAP semantics** attractive to heterogeneous IdPs (Oracle Unified Directory, OpenLDAP hybrids, simplified directory bridges). Shares backlog traceability (**`I-2026-0020`**) and eventual SPI grilling outcomes with **`ezkey-directory-microsoft-ad`**—technical overlap may unify implementation pieces later without collapsing branding clarity prematurely.

Nothing here connects to Ezkey production services until Ezkey publishes official directory integration contracts.

## Purpose

Demonstrate Ezkey recognises **LDAP-shaped corporate directories** broadly—not only Active Directory wording—while keeping Microsoft-specific nuance isolated in sibling repo naming for market scanning.

Operators searching “LDAP MFA sync” ought to recognise repository intent immediately.

## Relationship to Ezkey core

Ezkey authoritative domain modelling remains in [main Ezkey](https://github.com/mgagp/ezkey) per [`LIFECYCLE_GOVERNANCE.md`](https://github.com/mgagp/ezkey/blob/main/docs/LIFECYCLE_GOVERNANCE.md). Connector supplies mapping glue only once approved.

Catalog entry:

- [`docs/ECOSYSTEM_REPOSITORIES.md`](https://github.com/mgagp/ezkey/blob/main/docs/ECOSYSTEM_REPOSITORIES.md).

## Planned responsibilities (stub)

StartTLS vs LDAPS strategy, paging + modification timestamp filters for incremental reconcile, sane default attribute mappings (still TBD alongside product schema decisions), backoff + poison-entry quarantine behaviours.

## Non-goals

- Acting as universal meta-directory—Ezkey consumes authoritative truth; connectors must not redefine HR master data.

## Security

Least-privilege LDAP bind DN, IP allowlisting guidance, credential vaulting expectations documented alongside future operator runbooks—not inside git.

## Suggested GitHub topics

`ezkey`, `ezkey-ecosystem`, `shell`, `ldap`, `directory`, `identity-sync`
