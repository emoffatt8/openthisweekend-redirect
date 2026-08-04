# openthisweekend.abodeslc.com → openthisweekend.com

This repo exists for one reason: to keep the **old** address working.

Printed QR codes and signs (plus ~26 email subscribers) still point at
`openthisweekend.abodeslc.com`. The site itself moved to
**openthisweekend.com** on 2026-08-03 and lives in
[`emoffatt8/open-this-weekend`](https://github.com/emoffatt8/open-this-weekend).

GitHub Pages only answers to the one domain named in a repo's `CNAME` file, so
the old subdomain had to live somewhere. It lives here. The payoff over
GoDaddy's forwarding feature is **HTTPS**: GitHub issues a real Let's Encrypt
certificate for this name, so `https://openthisweekend.abodeslc.com` loads
without a security warning. GoDaddy forwarding has no certificate for a
subdomain and throws a scary error instead — which matters now that browsers
try https first.

`index.html` redirects in JavaScript so the path, query string, and hash all
survive the hop — `?agent=Liz` keeps lead attribution pointed at the right
agent, and `#mls=...` keeps shared routes intact. A `<meta refresh>` backs it
up for anyone without JavaScript.

**Don't delete this repo** until the printed materials are out of circulation.

## DNS
`openthisweekend.abodeslc.com` is a CNAME to `emoffatt8.github.io`, set in the
GoDaddy account that owns **abodeslc.com** — a different account from the one
that owns openthisweekend.com.
