Currently, the Stripe CLI supports triggering the following webhooks events:

```
charge.captured
charge.failed
charge.succeeded
customer.created
customer.updated
customer.source.created
customer.source.updated
customer.subscription.updated
invoice.created
invoice.finalized
invoice.payment_succeeded
invoice.updated
payment_intent.created
payment_intent.payment_failed
payment_intent.succeeded
payment_method.attached
```

Events are triggered by making corresponding requests against the Stripe API, setting up additional objects as necessary. This means that triggering events will have side effects and will have properly backed API objects.

All triggers are defined in `pkg/requests/examples.go`.