You can load Stripe status from the CLI instead of going to status.stripe.com. The CLI status loads from the status site, which is the canonical source of truth.

To load status, run:
```
$ stripe status
✔ All services are online.
As of: July 23, 2019 @ 07:52PM +00:00
```

The status command supports several different flags:
1. `--verbose` lists out individual Stripe system status using.
2. `--format json` has the CLI render the status as a JSON blob for easier grepping and for using with tools like `jq`.
3. `--poll` will continuously check the status site for changes
4. `--poll-rate` let's you specify how often to check the status site. The default is once every 60 seconds and this can be modified down to once every 5 seconds.
5. `--hide-spinner` will hide the spinner that's shown when polling.