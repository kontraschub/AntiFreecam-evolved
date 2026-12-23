# Porting Plan

## Goal

The old mod functionality is carried over to `AntiFreecam evolved` as closely as possible.

## Approach

1. Collect the source code of the old mods.
2. Determine the target version and modding framework for the new version.
3. Create a functional inventory.
4. Compare dependencies, events, hooks, and configuration points.
5. Implement the port in small, traceable commits.
6. Verify behavior against the old version.

## Old Mod Inventory

| Mod | Source | Status | Notes |
| --- | --- | --- | --- |
| AntiFreecam | https://github.com/Kesuaheli/AntiFreecam | analyzed | Fabric mod for server and client |
| Freecam | https://github.com/MinecraftFreecam/Freecam | analyzed | Target integration for Freecam 1.5.0-alpha.0 |

## New Target Platform

| Topic | Value |
| --- | --- |
| Game / application | Minecraft Java Edition |
| Version | 26.4.1 (final release) |
| Modding framework | Fabric |
| Programming language | Java 25 |
| Build system | Gradle 9.9.4 with Fabric Loom 1.20.2 |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.170.1+26.4.1 |

## Function Matrix

| Function | Old implementation | New implementation | Status | Deviation |
| --- | --- | --- | --- | --- |
| Mod ID | `antifreecam` | `antifreecam-evolved` | ported | Updated project identity |
| Shared initialization | Registration of `FreecamConfigS2CPacket` | Registration of `FreecamConfigClientboundPayload` | ported | Class names adapted to Mojang/Fabric 26.1 names |
| Required client mod | Disconnect if the client cannot send the payload | Disconnect if the client cannot send the payload | ported | Text changed to sentence case |
| Server setting | `forceCollision=true` in the configuration handshake | `forceCollision=true` in the configuration handshake | ported | none |
| Client reception | `ClientConfigurationNetworking.registerGlobalReceiver` | `ClientConfigurationNetworking.registerGlobalReceiver` | ported | Payload types adapted to 26.1 |
| Freecam detection | `FabricLoader.isModLoaded("freecam")` | `FabricLoader.isModLoaded("freecam")` | ported | none |
| Freecam collision enforcement | Mixin on `CollisionBehavior.isIgnored` | Mixin on `ModConfigImpl.ignoreCollisionWith` | ported | Freecam 1.5.0-alpha.0 retains the modern configuration target |
| WI Freecam collision enforcement | not available | Mixin applies Minecraft block collision handling to WI Freecam camera movement | ported | Enabled by the server setting or automatically in singleplayer |
| Data generator | Client data generator exists | not carried over | open | No functional contribution to the old behavior identified |

## Verification for 26.4.1

| Check | Result |
| --- | --- |
| Gradle build | Passed with Java 25 |
| Artifact | `build/libs/antifreecam-evolved-1.2.3+mc26.4.1.jar` |
| Camera Tweaks 1.11.3b-26.4 | Passed the in-world collision and render-distance tests |
| Client without Camera Tweaks | Passed startup |
| Dedicated server | Loaded the mod and created the default config before the EULA check |

## Open Points

- Verify multiplayer enforcement and the optional render-distance limit.
- Test Freecam, WI Freecam and Yannis' FreeCam with compatible releases.
- Decide whether the data generator from the old mod is still needed.
