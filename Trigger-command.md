The CLI will allow you to trigger a few test webhook events to conduct local testing. These test webhook events are real objects on the API and may trigger other webhook events as part of the test (e.g. triggering `payment_intent.succeeded` will also trigger `payment_intent.created`).

The webhook events we currently support are listed in the CLI help or on the [wiki page](https://github.com/stripe/stripe-cli/wiki/trigger:-supported-events).

To trigger an event, run:

```sh
$ stripe trigger <event>
```