# Project Report | Defensive Security Intro

## Scope

The guided TryHackMe exercise took place in a simulated SOC. I used the training dashboard to investigate a critical web security alert and contain the suspicious activity within the exercise.

## Investigation and response

| Stage | Action and observation |
| --- | --- |
| Detect | Reviewed the critical alert and prioritised the associated web activity for investigation. |
| Investigate | Identified the source in the training dashboard and reviewed attempts to access three pages. The available exercise records showed no successful access to sensitive information. |
| Respond | Applied three simulated defensive controls. Source blocking restricted traffic from the identified source, rate limiting restricted request frequency, and protective filtering screened traffic against the lab's rules. |
| Verify | Checked the training dashboard, which reported the threat as neutralised and recorded three of three controls as deployed. |

## Outcome and limitations

The supplied training brief records full room completion on 12 December 2026, with four of four tasks and 32 points. The deployment status and containment result apply to the training environment. They establish what the dashboard recorded within the exercise. Longer-term effectiveness and wider system impact were outside its scope.

## Learning reflection

The investigation reinforced the value of reviewing alert evidence before applying containment and then checking the result. In a production SOC, I would document the scope, check for legitimate traffic affected by any controls and monitor for further activity after containment.
