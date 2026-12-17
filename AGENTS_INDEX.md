# AGENTS_INDEX.md

Quick map of the IPBanProSDK repository for AI agents.

## Build basics

- Solution: `IPBanProSDK.sln`. Target framework `net11.0`. References `..\IPBan\IPBanCore`.
- Consumed by `..\IPBanPro` (IPBanProShared references it, and IPBanPro.sln includes it and its tests).

## Package policy

- Microsoft packages stay on the **11.0.x** line, matching the `net11.0` target.
- `Microsoft.AspNetCore.Mvc.Core` is the legacy 2.3.x package. Its chain resolves a vulnerable `Microsoft.AspNetCore.WebUtilities` 2.3.13 (GHSA-6527-9fp8-r4x6), so `IPBanProSDK.csproj` pins WebUtilities 2.3.15. Remove the pin once Mvc.Core depends on a fixed version.
- Tests: NUnit 5, NUnit3TestAdapter 6, Microsoft.NET.Test.Sdk / Microsoft.TestPlatform.TestHost 18.x, coverlet.collector.

## Layout

| Path | Purpose |
|---|---|
| `IPBanProBaseAPI.cs`, `IPBanProAPI.cs`, `IPBanProAdminAPI.cs` | API clients |
| `IPBanProCryptography.cs`, `IPBanCertificateCache.cs` | Crypto and certificate handling (BouncyCastle) |
| `IPBanProSDKExtensionMethods.cs` | Extension methods |
| `Interfaces/`, `Model/`, `Threading/`, `Utility/`, `WebSocket/` | Contracts, DTOs, threading helpers, utilities, websocket client |
| `IPBanProSDKTests/` | NUnit tests |

## JSON

- `Model/BaseModel.cs` `PropHelper` reads and writes the `Props` / `PropertiesJson` strings with the IPBanCore json helpers (`JsonSerializationHelper.TryParseNode`, `ParseObjectOrNew`). Invalid or non-object props read as empty and are replaced on the next set, instead of throwing. Use the same helpers for any other ad hoc json (see `..\IPBan\AGENTS_INDEX.md`).
