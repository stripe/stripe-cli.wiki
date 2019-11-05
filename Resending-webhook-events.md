# Resend an incoming webhook event

Sometimes it's useful to test behavior from a single webhook event you triggered. The CLI supports resending webhook events using the `events resend` command. With the event id, you can run:

```
stripe events resend <event id>
```
