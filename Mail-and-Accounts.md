Email is optional. A server without it works fine; email adds two things:
- **Checking addresses:** new accounts confirm their email with a code before they can sign in, so people can't sign up with someone else's address.
- **Password resets:** members reset a forgotten password themselves, with an emailed code.

## Setting it up

The setup wizard's email step (or the installer, or `concord-server --reconfigure`) writes the settings. By hand, add a `[mail]` section to `concord-server.toml`:

```toml
[mail]
smtp_host = "smtp.gmail.com"
smtp_port = 587
security = "starttls"
smtp_username = "you@gmail.com"
smtp_password = "an app password"
from = "My Concord <you@gmail.com>"
```

| Setting | What it is |
| --- | --- |
| `smtp_host`, `smtp_port` | Your provider's outgoing mail server. Port 587 with `starttls` is the usual; 465 goes with `tls`. |
| `security` | `starttls` (the default), `tls`, or `none` (only for a mail relay on the same machine) |
| `smtp_username`, `smtp_password` | The login for sending. Most providers want an **app password** here, not your normal one (Gmail: Google Account → Security → App passwords). |
| `from` | Who the emails come from |
| `require_verification` | `true` (the default) checks new accounts' addresses. `false` keeps password resets, but never holds up signing in. |

The file now holds a password, so keep it readable only by the account the server runs as.

**Test it** before telling anyone:

```sh
concord-server --test-mail you@example.com
```

It sends one email with your settings and says whether it worked.

Any provider that offers SMTP works: Gmail, Fastmail, your domain's host, or a sending service such as Resend, Postmark or Amazon SES.

## What members see

- **Signing up:** Concord shows a code screen, and the server emails a **6-character code**. Codes last 15 minutes and allow five wrong tries; a new one can be sent once a minute.
- **Forgot password:** **Ctrl+F** on the login screen, pick the server, enter the emailed code and a new password. Concord changes the password on the member's other servers too.
- **Changing email:** a new address waits until its owner enters the code sent to it.

The details for members are on [[Accounts and Profiles]].

## Existing accounts

Turning email on doesn't lock anyone out: accounts created before it count as verified.

## The admin email

`admin_email` in the server's settings makes the account with that address an admin. With email on, that happens only once the address is verified, so nobody can claim it by signing up with your address first. The first account created becomes the owner either way.

## Without email

Without `[mail]`, new accounts sign in straight away, and forgotten passwords are reset by you:

```sh
concord-server --reset-password someone@example.com
```

That gives the account a temporary password (printed for you to pass on) and signs it out everywhere. The member enters it on the **Ctrl+F** screen, in place of a code, and picks a new password. With Docker, run it inside the container: `docker compose exec server concord-server --reset-password someone@example.com`.

## Limits

Sign-ins, sign-ups and every account request are limited per address (a burst of 20, then 20 a minute), to slow down password guessing. Behind a proxy, set `real_ip_header` so each visitor counts separately (see [[Behind a Proxy]]).

Emails are matched without regard to capitals, and every sign-in is logged with the address it came from.
