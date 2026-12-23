# PQC Readiness Tracker: TLS Scanning Tools

This page tracks whether TLS scanning tools test a server's support for ML-KEM key exchange groups in TLS 1.3: the hybrid groups `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`, and the pure groups `MLKEM512`, `MLKEM768` and `MLKEM1024`. Organisations use these tools to find where post-quantum key exchange is available, and support differs by tool and version.

These trackers are a crowdsourced effort; please contribute by updating the status of tools you maintain or use.

## TLS Scanning Tools

| Tool | Version | Status | Hybrid ML-KEM Groups Tested | Pure ML-KEM Groups Tested | Notes / Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| pqaudit | >=0.4.0 | 🟡 Partial | `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` (offered together, not one by one) | `MLKEM768`, `MLKEM1024` (offered together, not one by one) | Rust CLI built on rustls/aws-lc-rs. Each handshake offers several groups and pqaudit reports the group the server selects, so a supported group that the server does not select is not reported. The default handshake offers all key exchange groups of rustls's aws-lc-rs provider. A raw TLS 1.3 probe, used for HelloRetryRequest detection and as a fallback group report when the default handshake reports no group, also offers `SecP384r1MLKEM1024`. If the group reported after these two probes is not post-quantum, a further TLS 1.3 handshake offers only `X25519MLKEM768`, `SecP256r1MLKEM768`, `MLKEM768` and `MLKEM1024`; this PQC-only handshake was added in 0.4.0. ([pqc_probe.rs at v0.4.0](https://github.com/YasogaN/pqaudit/blob/v0.4.0/src/probe/pqc_probe.rs), [changes v0.3.0...v0.4.0](https://github.com/YasogaN/pqaudit/compare/v0.3.0...v0.4.0), [README](https://github.com/YasogaN/pqaudit/blob/v0.4.0/README.md)) |
| sslscan | >=2.2.0 | 🟢 Supported | `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` | `MLKEM512`, `MLKEM768`, `MLKEM1024` | Post-quantum groups were added in 2.2.0, which also made OpenSSL 3.5.0 the minimum version to build against. The groups are enumerated by the key exchange group check, which runs by default (`--no-groups` turns it off). 2.2.5 adds detection of servers that accept only pure ML-KEM or `SecP*` hybrid groups. It also counts a TLS 1.3 group as supported only if the server's reply selects that group: earlier versions list every group as supported for a server that answers with a HelloRetryRequest for a different group, such as wolfSSL before 5.9.4 ([Changelog at 2.2.5](https://github.com/rbsec/sslscan/blob/2.2.5/Changelog), [sslscan#384](https://github.com/rbsec/sslscan/issues/384)). ([2.2.0 release notes](https://github.com/rbsec/sslscan/releases/tag/2.2.0), [group table in sslscan.c at 2.2.0](https://github.com/rbsec/sslscan/blob/2.2.0/sslscan.c)) |
| SSLyze | >=7.0.0 | 🟢 Supported | `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` | `MLKEM512`, `MLKEM768`, `MLKEM1024` | The `--supported_groups` check, new in 7.0.0 and replacing `--elliptic_curves`, tests each TLS 1.3 ML-KEM group in its own handshake (`set_groups_list([group])`) with the OpenSSL 4.0.0 client bundled in nassl, and reports the supported and rejected post-quantum groups. The TLS 1.3 group list comes from nassl, which SSLyze 7.0.0 requires at >=7.0. Before the checks run, a TLS 1.3 connectivity handshake offers `X25519MLKEM768` and classical groups only, so a TLS 1.3-only server that accepts none of these, for example one restricted to `SecP256r1MLKEM768` or to pure ML-KEM groups, is not scanned ([group list in tls_connection.py at 7.0.1](https://github.com/nabla-c0d3/sslyze/blob/7.0.1/sslyze/connection_helpers/tls_connection.py), reported in [sslyze#755](https://github.com/nabla-c0d3/sslyze/issues/755)). ML-KEM discovery was requested in sslyze#700 and released in 7.0.0. ([7.0.0 release notes](https://github.com/nabla-c0d3/sslyze/releases/tag/7.0.0), [supported_groups_plugin.py at 7.0.0](https://github.com/nabla-c0d3/sslyze/blob/7.0.0/sslyze/plugins/supported_groups_plugin.py), [setup.py at 7.0.0](https://github.com/nabla-c0d3/sslyze/blob/7.0.0/setup.py), [TLS 1.3 group list in nassl 7.0.0](https://github.com/nabla-c0d3/nassl/blob/7.0.0/nassl/ephemeral_key_info.py), [sslyze#700](https://github.com/nabla-c0d3/sslyze/issues/700)) |
| testssl.sh | >=3.2.0 | 🟢 Supported | `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` | `MLKEM512`, `MLKEM768`, `MLKEM1024` | The groups are tested in the forward secrecy check (`--fs`), which is part of the default run. With `--ssl-native`, results depend on the local OpenSSL; an open feature request by the maintainers proposes marking that mode as deprecated because it can give false negatives ([testssl.sh#3266](https://github.com/testssl/testssl.sh/issues/3266)). 3.3dev snapshots add checks for further draft hybrid groups. ([CHANGELOG](https://github.com/testssl/testssl.sh/blob/3.3dev/CHANGELOG.md), [v3.2.0 release](https://github.com/testssl/testssl.sh/releases/tag/v3.2.0), [group list in testssl.sh at v3.2.0](https://github.com/testssl/testssl.sh/blob/v3.2.0/testssl.sh)) |

Status: 🟢 Supported / 🟡 Partial / 🔴 Not Supported

### Status Definitions
- 🟢 **Supported**: a released version reports server support for each of the hybrid and pure ML-KEM groups listed above.
- 🟡 **Partial**: a released version tests only some of these groups, or reports ML-KEM support without a result for each group, or support exists only in unreleased code.
- 🔴 **Not Supported**: no released version tests ML-KEM groups.

## How to Contribute
1. Fork this repo.
2. Update the table above with new information or edits.
3. Submit a Pull Request with the tag `[PQC-Readiness]`.

## Guidance
* All linked information should point to an official repository or technical documentation. If you provide a link to a press release or product page, you will be asked to provide a different link.
* Please give the first version that tests the listed groups, and link the release notes, changelog, pull request or source code that shows it.
* Group names follow the IANA TLS Supported Groups registry.
* This page covers whether a tool can test a server's support for ML-KEM groups. What a particular client negotiates with that server, and post-quantum certificates, are out of scope.
* A server that rejects an ML-KEM group and a handshake that fails or times out are different results. Where known, please say in the notes whether the tool reports timeouts and connection errors separately from a rejected group, so that an error is not read as "not supported".
