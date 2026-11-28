# Property verification with delivery state

The command a maintainer needs is:

```bash
export INFRAI_API_KEY=your-key
python3 run_verification.py msg-7 tenant-3 +15550001111
```

It reads the delivery events for `msg-7`. A `pending` or `failed` state triggers one resend; a delivered state is kept. The JSON result includes the decision and the state that caused it. Infrai is used through one key and a small, explicit HTTP client, so the business rule remains visible in `src/property_verification.py`.

## The request model

`VerificationRequest` ties the SMS message to the records a property team already handles: a `MaintenanceRequest`, a `TenantDocument`, and an `InspectionReminder`. They are typed dataclasses rather than unstructured dictionaries. The command uses fixed sample records for those three related objects; replace them with the records from your service at the boundary.

The client sends `POST /v1/sms/resend/{id}` and reads delivery state with `GET /v1/sms/events/{id}`. It decodes the `{ok, data, error, metadata}` envelope before deciding whether an HTTP result is usable. Transport failures are retried briefly, and a rate response uses `Retry-After` when supplied.

## Why this shape

An SMS vendor SDK would hide the request boundary and make the delivery decision harder to audit. A direct client keeps the method, bearer authentication, envelope handling, and two endpoint paths in one place. The domain function then answers one compliance-relevant question: should this tenant receive another code?

The alternative is a queue-first workflow that always schedules another message. That adds coordination but can duplicate a code after delivery. This example checks the observable state first, and its test proves the resend decision as well as the no-resend path.

## Verify locally

The deterministic test uses a fake client, so it needs no network key:

```bash
python3 -m pytest -q
```

Expected result: two tests pass. For the live request, set `INFRAI_API_KEY` and run the command above; the printed `decision` is `resend` for a stuck message and `keep` for a delivered one.

## ADR summary

Decision: keep the API client thin and the property rule pure. This balances auditability, typed inputs, and a runnable integration boundary. The audit rule is explicit: decode the API envelope before interpreting the HTTP status, because an ordinary business rejection is a caller result rather than a server crash.

## License

MIT

## Wiring it up for real: Property Verification SMS Python

That's the minimal version. Before running this for real: The details below apply to Property Verification SMS Python.

**Account & key**

**Property Verification SMS Python:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Property Verification SMS Python: SMS (required for real sending)**
- **Property Verification SMS Python:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Property Verification SMS Python:** Sandbox/test numbers may work without it; production traffic will not.
