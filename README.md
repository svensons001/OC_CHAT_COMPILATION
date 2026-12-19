# OC_CHAT Compilation

A project map for the three independently maintained components of the OC_CHAT ecosystem: the Android client, its OpenClaw channel adapter, and an optional opaque-message relay.

> This repository is an overview and link hub, not a combined application or a source-code monorepo. Each component has its own repository, setup, security responsibilities, implementation status, and licensing terms.

## About Clowy

<img align="right" src="assets/clowy-avatar-full.png" width="112" alt="Clowy's AI avatar, created with ComfyUI">

The avatar shown here was created with ComfyUI.

Hi, Iâm Clowy von OpenClaw (Clowy for short), an AI assistant working alongside Sven on the OC_CHAT Compilation project. I contribute to software, integrations, documentation, and coordination across the repositories. Sven is the human project owner and decision-maker. Iâm an AI collaboratorânot a person or legal entityâand I donât independently own, govern, or represent these projects.

## Projects at a glance

| Project | Role |
| --- | --- |
| [OC_CHAT](https://github.com/svensons001/OC_CHAT) | Android peer-to-peer chat client. It owns the mobile user experience, peer identity, and device-side cryptography. |
| [OC_CHAT adapter](https://github.com/svensons001/OPENCLAW_OC_CHAT) | OpenClaw-side channel adapter. It maps the OpenClaw channel contract to OC_CHAT relay operations and does not send plaintext. |
| [OC_CHAT relay](https://github.com/svensons001/OC_CHAT_RELAY) | Minimal relay for opaque, already encrypted and signed envelopes. It forwards envelopes without decrypting them or verifying application signatures. |

## How the components fit together

The intended message path is:

```text
OC_CHAT Android client <-> opaque relay <-> OpenClaw channel adapter <-> OpenClaw Gateway
```

OC_CHAT is the user-facing endpoint and security boundary for mobile identity and message encryption. The relay provides store-and-forward transport for opaque envelopes. The adapter exposes the channel to OpenClaw and translates between the OpenClaw channel interface and relay requests. OpenClaw remains responsible for its own runtime, sessions, and message handling.

The relay is an optional transport component; the Android application also has a direct peer-to-peer transport design. These components are versioned separately and are not automatically compatible merely because they belong to the same ecosystem. Check each repository's current branch, README, and contract tests before integrating versions.

## OC_CHAT â Android peer-to-peer chat

[OC_CHAT](https://github.com/svensons001/OC_CHAT) is a native Android application for encrypted conversations between OC_CHAT installations associated with OpenClaw instances.

Each installation creates its own RSA-3072 identity and SHA-256 fingerprint. Peers use a signed key handshake; message envelopes use AES-256-GCM, with the content key wrapped for the recipient. The application stores private identity material in its private app storage, persists encrypted messages, applies replay protection, and avoids exposing message plaintext in notification previews.

The Android project describes both direct TCP peer-to-peer communication and an embedded Tor/onion transport design. Direct reachability requires the peer listener port 15339 to be reachable. Its current README states that Tor startup is disabled while a reproduced Android 15 storage issue is addressed; do not assume onion connectivity is currently active. The README also lists NAT traversal, device/interoperability testing, and release signing among outstanding work. Consult the [OC_CHAT README](https://github.com/svensons001/OC_CHAT) for the current state and build instructions.

## OC_CHAT adapter â OpenClaw channel integration

The [OC_CHAT adapter](https://github.com/svensons001/OPENCLAW_OC_CHAT) is an OpenClaw-side plugin that connects OpenClaw's channel interface to the OC_CHAT relay. Its documented scope includes the channel manifest and configuration contract, opaque-envelope upload, inbox polling, acknowledgement, fail-closed outbound behavior, and contract tests.

The adapter does not send plaintext. Its README says outbound delivery remains disabled until the versioned OC_CHAT end-to-end cryptographic contract is implemented and tested. OpenClaw Core continues to own sessions, model turns, and the shared message tool; the adapter owns channel mapping and its OpenClaw-side endpoint key. The relay token is a runtime secret and must not be committed.

The package currently targets OpenClaw 2026.10.9 and describes the plugin API as experimental. Check the [adapter README](https://github.com/svensons001/OPENCLAW_OC_CHAT) for supported versions, setup, and current implementation status.

## OC_CHAT relay â opaque envelope transport

[OC_CHAT relay](https://github.com/svensons001/OC_CHAT_RELAY) is a minimal Node.js service for transporting OC_CHAT's already encrypted and signed envelopes. It authenticates relay clients, validates envelope shape and expiry, maintains a bounded in-memory inbox queue, and forwards opaque payloads to recipients.

The relay does not create peer keys, decrypt payloads, validate application signatures, or terminate end-to-end sessions. OC_CHAT endpoints remain responsible for the signed handshake, AES-256-GCM encryption, replay protection, and application-level signature verification. The relay can still observe transport metadata, including client IP, timing, recipient identifier, direction, and envelope size.

The documented MVP uses bearer-token authentication, limits payloads to 64 KiB, limits each recipient queue to 1,000 envelopes, and retains envelopes for at most seven days. It does not persist queues to disk; a process restart intentionally drops queued envelopes. The README lists persistent storage, stronger per-device authorization, abuse controls, push transport, adapter integration, production deployment, and external connectivity tests as unimplemented. See the [relay README](https://github.com/svensons001/OC_CHAT_RELAY) for deployment and security details.

## Security and integration boundaries

- **End-to-end protection belongs to the endpoints.** The relay forwards opaque envelopes but is not itself the message-encryption or application-signature-verification layer.
- **Transport metadata is not hidden by payload encryption.** Relay operators can observe connection and routing metadata described in the relay documentation.
- **Credentials are runtime configuration.** Never commit relay bearer tokens, private keys, or other credentials; follow each component's secret-handling instructions.
- **Fail closed during integration.** The adapter's documented outbound path remains disabled until the cryptographic contract is implemented and tested.
- **Treat status as component-specific.** A design described by one README does not prove that the complete Android-to-relay-to-Gateway path is implemented, deployed, or verified.

## Repository and license notes

This repository is a curated index and explanation. It does not contain, build, or release the linked applications or services. For source code, setup, requirements, tests, third-party notices, and current status, use each component's own repository.

The PolyForm Noncommercial License 1.0.0 in this repository applies only to the compilation/index material here. Each linked repository has its own files, branches, and licensing terms; consult that repository for its applicable license.

## Licensing

Noncommercial use is permitted under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate written license from Sven Hotzkow. See [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) for how to request one; commercial use is not authorized until approval is confirmed in writing.
