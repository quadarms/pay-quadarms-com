# AGENTS.md — quadarms/pay-quadarms-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-quadarms-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/quadarms.com/pay-quadarms-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
