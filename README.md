# Banking REST API testing
### Can a customer safely retry a bill payment after a timeout?

A customer submits a bill payment and sees a timeout. The bank may already have saved the payment. A second submission could create a duplicate charge.

This portfolio case study examines how a client can recover the original payment and how the API handles conflicting instructions.

**Test run** · 22 HTTP requests · 51 assertions passed · 0 failures  
**Tools** · Postman, Newman, Node.js, JUnit XML

![Newman run summary showing 51 successful assertions](summary.png)

## What the tests showed

| Business risk | Observed behavior |
| --- | --- |
| Duplicate payment | Repeating the original request with the same idempotency key returned the existing payment ID. |
| Accidental change to the amount | Reusing the key with a different amount returned HTTP 409. The original amount remained unchanged. |
| Unclear cancellation status | Reading the payment after cancellation confirmed its status had changed from pending to cancelled. |
| Invalid payment instructions | The service rejected unsupported currency, invalid amounts, a missing payee and an overlong memo. |

## The timeout case

The simulated gateway returned HTTP 504 after the service saved the payment. A retry with the original key returned HTTP 200. A further retry returned the same payment ID. A new creation response (HTTP 201) would have failed the test.

![HTTP checks for the timeout and two successful retries](recovery.png)

**Product recommendation** — Preserve the original payment reference during recovery. Show the customer that confirmation is pending until the service returns a definitive result.

## Scope and limitations

This exercise used fictional data and a local, in-memory service. It verifies API responses within one session. Production approval would also require ledger reconciliation, concurrent retry tests and recovery after a service restart.

A guided walkthrough is available during an interview.
