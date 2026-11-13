# Chattel has moved into the Halcyon repository

Chattel is now developed inside the Halcyon repository (GitHub `HalcyonGrid/halcyon`),
next to the WHIP client it uses and Halcyon, its main consumer, decided in Halcyon's
ADR 0026. It is still a separate NuGet package with its own version (3.0.0) and licence
(MIT), published from there by a tag (`chattel/v3.0.0`; see `docs/chattel/releasing.md`
in Halcyon). Do not develop it here any more; this repository should be archived.

Where it is now (Halcyon, branch `modernize/dotnet11` until that is merged):

| Here | In Halcyon |
| --- | --- |
| `Source/Chattel/`, `Source/Chattel-AssetTools/` | `InWorldz/Chattel/`, `InWorldz/Chattel-AssetTools/` |
| `README.md`, `CHANGELOG.md`, `LICENSE`, `AGENTS.md` | `InWorldz/Chattel/` |
| `Source/ChattelTests/`, `Source/Chattel-AssetToolsTests/` | `tests/ChattelTests/`, `tests/Chattel-AssetToolsTests/` |
| `tests/Chattel.IntegrationTests/` | `tests/Chattel.IntegrationTests/` |
| `Source/SpeedTests/`, `samples/QuickStart/` | `tools/Chattel.SpeedTests/`, `samples/Chattel.QuickStart/` |
| `docs/` and its decision records | `docs/chattel/`, `docs/chattel/adr/` (cited as `ADR chattel/NNNN`) |

**History.** Branch `modernize/dotnet-latest` (the 3.0 modernization on top of `master`,
160 commits, never pushed) was imported with `git filter-repo` (paths rewritten, so
`git log --follow` works) in Halcyon's merge commit `765e7086` ("Import Chattel with its
history"). Halcyon now builds Chattel from source, and Chattel builds the WHIP client
from source (`InWorldz/Halcyon.Whip.Client`) instead of the InWorldz.Whip.Client 1.1.0.6
package. All 502 unit tests and the integration tests, including the round trip against
a real WHIP server, pass there.

**Not imported:**

- The stash "pre-modernization local edits" (HintPath hacks into `../../bin`, made
  obsolete by the SDK-style projects).
- The remote branches `ExtensibleNiniConfig` and `code_coverage`, which were never
  reviewed against the 3.0 code.
- The local branch `docs/backfill-adrs` (its records are the same as commit `be76f87`,
  which was imported).
- The solution, build props, mise file and workflows of this repository, replaced by
  Halcyon's; they remain in the imported history.
- Tags.
