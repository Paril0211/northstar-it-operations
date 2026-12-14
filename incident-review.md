# Finance VPN Incident Review

## Executive summary
Eighteen Finance users could not establish VPN sessions before the payroll cutoff. The incident was prioritized above routine work, service was restored, and payroll access was validated with two test users.

## Impact
- Affected users: 18 Finance staff
- Business process: Payroll processing
- Workaround: None during the outage
- Priority: Highest

## Timeline
- 08:55: Service desk received the first Finance VPN report.
- 09:00: Impact and urgency review raised the incident to Highest priority.
- 09:05: Initial customer acknowledgement was posted.
- 09:18: Network team identified an expired identity-provider signing certificate.
- 09:28: The certificate was replaced.
- 09:32: Authentication passed and two Finance test users connected.
- 09:35: The service desk posted the resolution and completed the incident.

- ## Root cause
The VPN gateway's identity-provider signing certificate expired without an active renewal alert or clearly confirmed owner.

## What went well
- Business impact and urgency were assessed before queue order.
- Finance received a time-bound acknowledgement.
- Recovery was validated with two user tests before closure.

## What needs improvement
- Certificate expiry was not monitored.
- Renewal ownership was unclear.
- The runbook did not include a certificate validation check.

## Follow-up actions
- Add expiry monitoring with alerts before the renewal window.
- Assign a named owner and backup owner for certificate renewal.
- Add certificate validation to the VPN incident runbook.
- Review the preventive actions at the next operations meeting.

## Shift handoff
The sign-in incident is resolved and linked to a knowledge article. The Finance VPN incident is resolved with follow-up actions recorded. The PDF editor request remains Low priority and can be scheduled before Friday.
