# chromaterm-config

Regex highlighting for SSH sessions and logs with [ChromaTerm](https://github.com/hSaria/ChromaTerm): FIX protocol messages, timestamps and generic error/warning keywords.

## Install (WSL / Linux)

```bash
pipx install chromaterm
mkdir -p ~/.config/chromaterm
curl -fsSL https://raw.githubusercontent.com/Athens556/chromaterm-config/main/chromaterm.yml -o ~/.config/chromaterm/chromaterm.yml
echo 'alias ssh="ct ssh"' >> ~/.bashrc
echo 'export COLORTERM=truecolor' >> ~/.bashrc
source ~/.bashrc
```

If `~/.chromaterm.yml` exists, delete it: it is read before the `~/.config` path.

## What gets highlighted

| Color | Matches |
|---|---|
| Orange on dark | Dates, times (`1:00`, `11:00`, `9:05 PM`, to ns), datetimes, FIX `52=`/`60=` times, epoch s/ms/µs/ns |
| Red bold | `35=3` Reject, `35=5` Logout, `35=j` BusinessReject, `35=9` CancelReject, `39=8`/`150=8` rejected, logout/disconnect, fatal/exception/critical/panic |
| Orange | Reject reasons: `58`, `373`, `102`, `103`, `380` |
| Cyan bold | `35=A` Logon, logon/logged on |
| Yellow bold | `35=1` TestRequest, `35=2` ResendRequest, `35=4` SequenceReset, `123=Y`, `43=Y`, `97=Y`, `39=4` |
| Green bold | `39=1`/`39=2` fills, `150=1/2/F` |
| Dim | `35=0` Heartbeat |
| Pink | `49`/`56` CompIDs |
| Bold | `11`/`41` ClOrdIDs, `55` Symbol |

FIX tags match with `|` or SOH (`\x01`) delimiters, and only at a field start, so `135=5` does not trigger `35=5`.

Custom rules sit above ChromaTerm's defaults on purpose: with `exclusive: true`, the first matching rule wins.
