# Self-Hosted Infisical Sends No Invite or MFA Emails: How to Configure and Test SMTP

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, SMTP, Email, Troubleshooting

Description: Diagnose missing Infisical invitation and email MFA messages by checking effective SMTP settings, TLS, authentication, sender acceptance, and the application workflow separately.

An Infisical login page can work while every outgoing email fails. A configured SMTP hostname does not prove that the application can authenticate to the relay, that the relay accepts your sender address, or that the recipient receives the message.

This guide uses **Infisical v0.167.17** as its source reference. It covers a generic authenticated SMTP relay, with a diagnostic that checks TLS and authentication before optionally sending one harmless message to a mailbox you control. Run the diagnostic from the application network, or an authorized environment with equivalent DNS, routing, egress rules, and certificate trust.

## Establish whether an email was actually requested

Choose one controlled reproduction: resend an organization invitation to a test account, or start a login that uses **email MFA**. A login using an authenticator app does not necessarily request an email. In the pinned [MFA challenge code](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/auth/auth-login-service.ts), the initial email is sent when the selected method is email and the account has an email address.

Record the time, recipient, action, and application replica handling it. Check the application error and surrounding logs. Avoid copying invitation links, MFA codes, credentials, or complete email bodies into incident tickets.

Two source details help interpret apparently successful operations:

- `isSmtpConfigured` is based on whether `SMTP_HOST` is present. It is not a connection test.
- Without SMTP, the organization resend-invitation path can return a link instead of sending mail. The mail service also has a fallback that logs rendered email content when no host is configured.

Those behaviors are visible in the [configuration](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/lib/config/env.ts), [invitation resend path](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/org/org-service.ts), and [SMTP service](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/services/smtp/smtp-service.ts). Treat a missing-host log as evidence of missing effective configuration, and protect logs that may contain email content.

## Configure a consistent transport

For a provider offering authenticated submission with STARTTLS on port 587, add these values to the application's existing environment. Replace the example host, username, password, and sender with the provider's SMTP settings:

```dotenv
SITE_URL=https://secrets.example.com
SMTP_HOST=smtp.provider.example
SMTP_PORT=587
SMTP_USERNAME=your-smtp-username
SMTP_PASSWORD=replace-with-smtp-credential
SMTP_FROM_ADDRESS=infisical@example.com
SMTP_FROM_NAME=Infisical
SMTP_HELO_HOST=secrets.example.com
SMTP_IGNORE_TLS=false
SMTP_REQUIRE_TLS=true
SMTP_TLS_REJECT_UNAUTHORIZED=true
```

Keep credentials in your deployment's existing secret mechanism. Use the provider's SMTP credentials; do not assume an ordinary account password or an arbitrary API key is accepted. The relay may also require a verified sender address or domain. `SMTP_FROM_ADDRESS` is the sending identity, which can differ from the SMTP login username.

`SMTP_HELO_HOST` is the hostname announced to the relay. Use a valid name accepted by your provider if it checks greetings; a random container hostname may be unsuitable. `SITE_URL` controls application links, so it must be the public Infisical origin. A correct SMTP connection cannot repair an invitation pointing to the wrong site.

The pinned [SMTP formatter](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/lib/config/env.ts) makes these choices:

| Setting | Behavior to verify |
| --- | --- |
| Port `465` | Uses TLS immediately on connection |
| Port `587` or another non-465 port | Uses the non-implicit transport; with the settings above, requires STARTTLS |
| Username and password | Both must be nonempty for Infisical to construct the authentication configuration |
| `SMTP_IGNORE_TLS=true` | Disables the STARTTLS requirement, even if `SMTP_REQUIRE_TLS=true`; do not use it to repair a production TLS failure |
| `SMTP_TLS_REJECT_UNAUTHORIZED=true` | Keeps certificate validation enabled |

If your provider specifies implicit TLS on 465, change `SMTP_PORT` to `465`. There is no need to invent an `SMTP_SECURE` setting for this release. A provider's nonstandard implicit-TLS port needs separate compatibility assessment because this formatter derives implicit mode from port 465. Nodemailer's [SMTP transport documentation](https://nodemailer.com/smtp) explains the distinction between implicit TLS and STARTTLS.

For an internal relay with a private CA, configure `SMTP_CUSTOM_CA_CERT` with the base64 encoding of its CA PEM bundle. This command produces one line from a public CA file:

```bash
python3 -c 'import base64,pathlib; print(base64.b64encode(pathlib.Path("smtp-ca.pem").read_bytes()).decode("ascii"))'
```

Install that value through your normal configuration mechanism while retaining certificate verification. Use the relay hostname covered by its certificate. See Infisical's [email environment settings](https://infisical.com/docs/self-hosting/configuration/envars).

Recreate or restart every relevant application replica with the new environment. Verify the effective host, port, sender, TLS booleans, and whether credentials are populated without dumping the entire environment or printing the password. An old replica can make a fixed configuration appear intermittent.

## Test TLS and authentication without sending an email

Save the following as `smtp-check.py` in an authorized diagnostic environment with Python 3. It uses the standard library, requires certificate validation, and sends no message unless `--send` is supplied. It reads exported environment variables, not an application's `.env` file automatically.

`SMTP_TEST_MODE` is a setting for this diagnostic only: use `starttls` for the 587 example or `implicit` for a provider's 465 endpoint. It is not an Infisical environment variable.

```python
import argparse
import base64
import getpass
import os
import smtplib
import ssl
from email.message import EmailMessage

parser = argparse.ArgumentParser()
parser.add_argument("--send", action="store_true")
args = parser.parse_args()

host = os.environ["SMTP_HOST"]
port = int(os.environ.get("SMTP_PORT", "587"))
mode = os.environ.get("SMTP_TEST_MODE", "starttls")
if mode not in {"starttls", "implicit"}:
    raise SystemExit("SMTP_TEST_MODE must be starttls or implicit")
username = os.environ["SMTP_USERNAME"]
if not username:
    raise SystemExit("This diagnostic requires an SMTP username")
password = os.environ.get("SMTP_PASSWORD") or getpass.getpass("SMTP password: ")
if not password:
    raise SystemExit("SMTP password must not be empty")

ca = os.environ.get("SMTP_CUSTOM_CA_CERT")
ca_pem = base64.b64decode(ca, validate=True).decode("ascii") if ca else None
context = ssl.create_default_context(cadata=ca_pem)
options = {"timeout": 20}
if os.environ.get("SMTP_HELO_HOST"):
    options["local_hostname"] = os.environ["SMTP_HELO_HOST"]

message = None
if args.send:
    message = EmailMessage()
    message["From"] = os.environ["SMTP_FROM_ADDRESS"]
    message["To"] = os.environ["SMTP_TEST_RECIPIENT"]
    message["Subject"] = "Infisical SMTP diagnostic"
    message.set_content("Diagnostic only. No credentials or authentication codes.")

if mode == "implicit":
    client = smtplib.SMTP_SSL(host, port, context=context, **options)
else:
    client = smtplib.SMTP(host, port, **options)

with client:
    client.ehlo()
    if mode == "starttls":
        client.starttls(context=context)
        client.ehlo()
    client.login(username, password)
    print("TLS and SMTP authentication passed; no delivery proven.")
    if message is not None:
        refused = client.send_message(message)
        if refused:
            raise SystemExit(f"Recipients refused: {refused}")
        print("SMTP server accepted the message; check recipient delivery separately.")
```

Export the diagnostic connection settings and run it. Leave the password out of the command line; the script prompts when `SMTP_PASSWORD` is absent:

```bash
export SMTP_HOST=smtp.provider.example
export SMTP_PORT=587
export SMTP_USERNAME=your-smtp-username
export SMTP_HELO_HOST=secrets.example.com
export SMTP_FROM_ADDRESS=infisical@example.com
export SMTP_TEST_MODE=starttls
python3 smtp-check.py
```

A successful run establishes this client's TLS and authentication path. It has not tested the envelope sender, recipient policy, message body, or Infisical's own process environment. Python's [SMTP client documentation](https://docs.python.org/3/library/smtplib.html) describes the STARTTLS upgrade, the required new greeting afterward, and authentication errors. This is an independent diagnostic client, so its supported authentication mechanisms and CA environment can differ from Infisical's Nodemailer client.

## Send one controlled diagnostic, then retry the application action

When the connection check passes, choose a test mailbox you control and explicitly request one message:

```bash
SMTP_TEST_RECIPIENT=your-controlled-mailbox@example.com python3 smtp-check.py --send
```

If the SMTP server accepts it, check the provider's delivery events and the recipient's inbox or quarantine. Acceptance is not proof of delivery. Provider-side sender verification, recipient restrictions, suppression lists, quotas, and recipient filtering can still matter. Use the provider's own error or delivery-event details to identify the applicable restriction.

Then resend one invitation or request one email MFA challenge in Infisical. If the Python test succeeds but the application fails, compare the application replica's effective settings, network path, CA bundle, and greeting hostname with the diagnostic. Read the application's error; do not assume the successful probe used identical settings.

| Failure evidence | Next check |
| --- | --- |
| DNS error, refused connection, timeout | Hostname, port, egress policy, relay availability, and the network where the check ran |
| Certificate verification failure | Relay hostname, complete certificate chain, trusted CA, and system clock |
| STARTTLS unsupported or TLS protocol error | Correct endpoint/port and transport mode; do not disable verification to hide the mismatch |
| `SMTPAuthenticationError`, commonly a `535` response | SMTP credentials, authentication policy, and whether both application credential variables are populated |
| Sender or recipient rejected | Authorized From address, recipient restrictions, and the provider's exact SMTP response |
| Accepted by relay, missing at recipient | Delivery events, bounces, suppression, spam or quarantine |
| Diagnostic succeeds, Infisical does not send | Effective application configuration, the selected MFA method, invitation permissions/limits, and errors before the mail call |

Stop repeated retries once you have a useful error. Repeated invitations or MFA challenges can hit application or provider limits and make the original problem harder to interpret. After fixing delivery, confirm the invitation opens the correct public `SITE_URL` and that a newly requested email MFA code completes the intended login.

The diagnostic was exercised against private loopback SMTP listeners with local certificates, including STARTTLS and implicit TLS, authentication rejection, recipient rejection, missing STARTTLS, and untrusted certificates. No message was sent to an external recipient. These checks validate the published diagnostic; live Infisical email rendering, provider policy, and inbox delivery still require the controlled application test above.
