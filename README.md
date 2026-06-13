# mailman3-sendmail

A small connector that lets **sendmail** deliver mail to **Mailman 3** over LMTP
straight from `/etc/aliases` — no Postfix, no extra MTA transport maps required.

Mailman 3 listens on an LMTP socket (default `127.0.0.1:8024`) and expects an
MTA to hand messages to it. Postfix has a native LMTP transport for this, but
sendmail does not. `mailman3-lmtp-inject` fills that gap: it reads a message on
stdin, normalizes it, and injects it into Mailman's LMTP listener. Because it is
a plain command, you can drive it directly from a pipe alias.

## How it works

```
sender → sendmail → /etc/aliases (pipe) → smrsh → mailman3-lmtp-inject → LMTP → Mailman 3
```

1. sendmail matches a list address in `/etc/aliases` and runs the configured
   pipe command.
2. For security, sendmail runs piped commands through **smrsh** (the sendmail
   restricted shell), which only executes programs found in its program
   directory (typically `/etc/smrsh` or `/usr/lib/smrsh`).
3. `mailman3-lmtp-inject` reads the message from stdin, normalizes it, opens an
   LMTP connection to Mailman, and delivers it.
4. The script's exit code tells sendmail what to do: success, temporary failure
   (queue and retry), or permanent failure (bounce).

## Why a dedicated script instead of `smtplib.sendmail()`

The injector implements the LMTP `DATA` phase itself rather than relying on
Python's `smtplib`, because Mailman 3's `aiosmtpd`-based listener is strict
about line length and message framing. The script:

- Strips a leading mbox `From ` envelope line if sendmail prepended one.
- Re-wraps over-long base64 bodies at the standard 76-char boundary
  (RFC 2045 §6.8) and folds over-long text lines (RFC 5321 §4.5.3.1.6).
- Normalizes all line endings to CRLF and does its own RFC 5321 §4.5.2
  dot-stuffing, then re-checks line lengths *after* stuffing — the check
  `smtplib.data()` never performs.
- Omits the `SIZE=` parameter on `MAIL FROM`, which some Mailman/aiosmtpd
  versions mis-report as `500 Line too long`.

This avoids the spurious `500 Line too long` rejections you otherwise hit on
real-world mail with long base64 attachments or unwrapped text.

## Requirements

- Python 3.9+ (uses `X | Y` type-hint syntax)
- A running Mailman 3 with its LMTP listener enabled
- sendmail with smrsh (the default configuration on most distributions)

## Installation

1. Copy or symlink the script into the smrsh program directory. smrsh only runs
   programs found there, so this step is required:

   ```sh
   sudo install -m 755 mailman3-lmtp-inject /etc/smrsh/
   # or, on some distributions:
   sudo install -m 755 mailman3-lmtp-inject /usr/lib/smrsh/
   ```

   Check the `smrsh` path your build uses (look for `confEBINDIR` / the smrsh
   compiled-in directory) if neither of the above matches.

2. Edit the configuration block at the top of the script if your setup differs
   from the defaults:

   ```python
   LMTP_HOST = "127.0.0.1"
   LMTP_PORT = 8024
   LOG_FILE  = "/var/log/mailman3-lmtp-inject.log"   # set None to disable
   ```

3. Add the list addresses to `/etc/aliases`. For each Mailman list you need one
   alias per posting address Mailman expects. For a list `listname@example.com`:

   ```aliases
   listname:              "|mailman3-lmtp-inject listname@example.com"
   listname-bounces:      "|mailman3-lmtp-inject listname-bounces@example.com"
   listname-confirm:      "|mailman3-lmtp-inject listname-confirm@example.com"
   listname-join:         "|mailman3-lmtp-inject listname-join@example.com"
   listname-leave:        "|mailman3-lmtp-inject listname-leave@example.com"
   listname-owner:        "|mailman3-lmtp-inject listname-owner@example.com"
   listname-request:      "|mailman3-lmtp-inject listname-request@example.com"
   listname-subscribe:    "|mailman3-lmtp-inject listname-subscribe@example.com"
   listname-unsubscribe:  "|mailman3-lmtp-inject listname-unsubscribe@example.com"
   ```

   Note the command is given as a bare program name (no path) — smrsh resolves
   it from its program directory. Run `sudo newaliases` afterwards.

## Usage

```
mailman3-lmtp-inject <recipient@domain>
```

The message is read from stdin. The envelope sender is taken from the `SENDER`
environment variable, which sendmail sets for pipe aliases.

## Exit codes

The script uses `sysexits.h` conventions so sendmail handles failures correctly:

| Code  | Meaning                                                        |
|-------|---------------------------------------------------------------|
| `0`   | Success.                                                       |
| `75`  | `EX_TEMPFAIL` — sendmail queues the message and retries later. |
| other | Permanent failure — sendmail bounces to the sender.           |

## Logging

By default the script logs at `DEBUG` level to both stderr and
`/var/log/mailman3-lmtp-inject.log`. Set `LOG_FILE = None` to log to stderr
only. The log records each delivery, the LMTP dialogue, and any line-folding or
normalization it applied — useful when diagnosing rejected messages.

## License

MIT — see [LICENSE](LICENSE).

## Author

Ondrej Filip — <feela@network.cz>
