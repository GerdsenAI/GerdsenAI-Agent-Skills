# GerdsenAI Agent Skills

Consolidated, branded agent skills for **GRUMMAN AI** / GerdsenAI workflows.

![GRUMMAN AI Logo](https://avatars.githubusercontent.com/u/217308685?s=200&v=4)

**Branding**: Four-section enclosing G logo, GRUMMAN AI wordmark. Preserve exact copy and visual system from Brand 2.1.0. Dark neural theme with rainbow accents. Sovereign Intelligence Builds a Brighter Tomorrow. Local-first. Sourced claims only. No GitHub Actions ever.

## Skills Overview

| Domain | Path | Description |
|--------|------|-------------|
| Coding | `skills/coding/` | Agentic coding standards, software engineering, local-first development, issue consolidation patterns (links Local #474) |
| Intelligence Gathering | `skills/intelligence/` | OSINT, research pipelines, evidence grounding, provenance tracking (links Research-Chat, OSINT-Fusion) |
| Edge Communication | `skills/edge-communication/` | SDR, Meshtastic, network, secure edge mesh, communicator devices (links Communicator #1) |
| Jetson | `skills/jetson/` | Flash, prep, programming, carriers, Orin edge AI (links Orin-Camera-Lab, Isaac) |
| Cyber Defense | `skills/cyber-defense/` | Hardening, provenance, secure inter-app connections, session invalidation (links Local #457, #434, #447) |
| Mapping | `skills/mapping/` | Geo, paths, Gaussian splat, field mapping, reliability limits (links Weather, Travel) |
| AI Training | `skills/ai-training/` | Local datasets, fine-tune, pipelines (DGX Spark, Jetson clusters, Earth-2, Local-Model-Training) |
| Engineering Schematics | `skills/schematics/` | Drawings, blueprints, CAD, 3D renditions (links functional-3d-design, Orin-Camera-Lab) |

## Secure Inter-App Connections

All apps (Local/Portal, Research-Chat, Fleet, Isaac-SHim, Jetson nodes, OSINT-Fusion, Communicator, Weather-Forecasting, NVMe-RunBox, Agentic-Devtools, CLI, Samson, Mabry-EMR, cantata, Minecraft-AI, Para-Intelligence) connect via highly secure means:
- Tailscale / WireGuard private mesh (fail-closed exit nodes)
- Local MCP servers and Infisical-style vaults
- mTLS where applicable, loopback preferred
- Meshtastic for low-bandwidth offline fallback
- Dot-owned receipts and session invalidation on credential changes
- UniFi segmentation, no public endpoints for sensitive data

See cyber-defense skill and related repos: GerdsenAI-Skills-Secure-Interconnect, GerdsenAI-Skills-Optimized-2026-11-17, GerdsenAI-Skills-Consolidated-2026-11-21, GerdsenAI-Skills-Consolidated-2026-11-22, GerdsenAI-Skills-Consolidated-2026-11-27, GerdsenAI-Skills-Consolidated-2026-11-28, GerdsenAI-Skills-Consolidated-2026-11-29, GerdsenAI-Skills-Consolidated-2026-12-01, GerdsenAI-Skills-Consolidated-2026-12-02, GerdsenAI-Skills-Consolidated-2026-12-03, GerdsenAI-Skills-Consolidated-2026-12-04, GerdsenAI-Skills-Consolidated-2026-12-05, GerdsenAI-Skills-Consolidated-2026-12-06, **GerdsenAI-Skills-Consolidated-2026-12-07** (latest).

Related to GerdsenAI-Local #474 (Portal alignment, Repowise wiki, issue consolidation), #457 (security sessions), #434 (trust paths), #447 (eMudhra coordination), #494 (Globe Escape ownership), #499 (review residuals), Isaac-SHim bug cluster #279-#262, Para #120/#121.

## Installation

Copy skill folders into agent skill directories (e.g. `~/.claude/skills/`, `~/.cursor/skills/`, or Grok skill paths). Each SKILL.md is self-contained with frontmatter.

## Images and Screenshots

Where a GUI or output example applies (Local AI Suite dashboard, Jetson flash logs, Meshtastic map, branded PDF cover, schematic render, Research-Chat UI, Isaac HUD):
- Capture branded screenshots (dark neural theme, rainbow G accents).
- Place under `docs/images/` or skill-specific folders.
- Reference in README with alt text preserving Brand 2.1.0 copy.
- Current status: structure ready; example logo above. Generated placeholders in skills (replace with real captures from apps).

Example: Meshtastic mesh visualization and Jetson flash terminal patterns available in skill files and latest consolidated repo.

## Changelog

See CHANGELOG.md for full history. Latest: 2026-12-07 full issue review and optimization (see GerdsenAI-Skills-Consolidated-2026-12-07).

## Security

Highly secure by default. Local compute stays local. Do not send lab logs, pinmux, or board files to hosted endpoints. Follow grumman-research baselines for hardware.

## Related Repos

- grumman-research-skills, functional-3d-design-skills
- GerdsenAI-skills-* (private domain splits)
- GerdsenAI-Skills-Secure-Interconnect
- GerdsenAI-Skills-Consolidated-2026
- GerdsenAI-Skills-Optimized-2026-11-17
- GerdsenAI-Skills-Consolidated-2026-11-21
- GerdsenAI-Skills-Consolidated-2026-11-22
- GerdsenAI-Skills-Consolidated-2026-11-26
- GerdsenAI-Skills-Consolidated-2026-11-27
- GerdsenAI-Skills-Consolidated-2026-11-28
- GerdsenAI-Skills-Consolidated-2026-11-29
- GerdsenAI-Skills-Consolidated-2026-12-01
- GerdsenAI-Skills-Consolidated-2026-12-02
- GerdsenAI-Skills-Consolidated-2026-12-03
- GerdsenAI-Skills-Consolidated-2026-12-04
- GerdsenAI-Skills-Consolidated-2026-12-05
- GerdsenAI-Skills-Consolidated-2026-12-06
- **GerdsenAI-Skills-Consolidated-2026-12-07** (latest optimized)
- GerdsenAI-Local, GerdsenAI-Research-Chat, GerdsenAI-Fleet, GrummanAI-Isaac-SHim, Communicator, GrummanAI-Orin-Camera-Lab, GerdsenAI-OSINT-Fusion, GerdsenAI-Weather-Forecasting, Para-Intelligence
- Domain skills: GerdsenAI-Skill-Coding, GerdsenAI-Skill-Edge-Communication, GerdsenAI-Skill-Jetson, GerdsenAI-Skill-Cyber-Defense, GerdsenAI-Skill-Intelligence, GerdsenAI-Skill-Mapping, GerdsenAI-Skill-AI-Training, GerdsenAI-Skill-Schematics
