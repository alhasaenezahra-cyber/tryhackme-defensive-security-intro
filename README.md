# Defensive Security Intro | TryHackMe

I completed a guided security operations centre (SOC) exercise involving suspicious web activity. I triaged a critical alert, reviewed attempted page access, applied simulated containment controls and checked the recorded outcome.

| Training record | Detail |
| --- | --- |
| Room | [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro) |
| Completion date | 12 December 2026 |
| Achievement | 100% complete, four of four tasks and 32 points, as reported in the supplied training brief |
| Environment | Authorised TryHackMe simulation |

## Investigation workflow

![Detect a critical alert, investigate attempted web access, respond with defensive controls and verify the dashboard outcome.](diagrams/defensive-investigation-workflow.svg)

The dashboard showed attempts to access three pages and recorded no successful access to sensitive information. I applied source blocking, rate limiting and protective filtering. The dashboard reported the simulated threat as neutralised and recorded all three controls as deployed.

## Skills practised

- Prioritising a critical security alert and reviewing the associated evidence.
- Correlating a reported source with attempted web access.
- Applying simulated containment controls and checking their deployment.
- Documenting the outcome and the limits of the available evidence.

Read the [project report](docs/project-report.md) and the [evidence folder notes](evidence/README.md).

## Acknowledgements and disclaimer

This independent portfolio entry records personal learning from the guided TryHackMe Defensive Security Intro room. All practical activity took place in an authorised simulated environment. The exercise was training and provides no evidence of production incident response or professional employment. TryHackMe trademarks and training materials belong to their respective owners.
