# Closed as-is

|              |                                                               |
| :----------- | :------------------------------------------------------------ |
| **Status**   | Waiting for a later review by the product owner               |
| **Audience** | Product owner and maintainers                                 |
| **Evidence** | The full entry for each id is in the [register](tech-debt.md) |

Findings that were closed without changing the behavior they describe. Review each one and either confirm it or reopen it. Until then, nobody works on them.

## Code we kept

| Id         | What stays as it is                                                                                     | Why                                                                             | Reopen if                                                                                 |
| :--------- | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| TD-SRV-023 | The phone approval dialog exists but never opens. Sign-in waits 90 s for the approval without saying so | On Windows SteamCMD's request arrives only after it exits. Linux is not checked | Users miss the approval request, or Linux delivers the text in time: show the dialog then |
