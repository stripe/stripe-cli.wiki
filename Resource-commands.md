You can easily make API requests using the CLI:

```sh
$ stripe charges retrieve ch_123
$ stripe charges create --amount=100 --currency=usd --source=tok_visa
$ stripe charges update ch_123 -d "metadata[key]=value"
```

The Stripe CLI has commands available to interact with all Stripe API resources. For example, with charges you could write:

```
$ stripe charges create --amount=100 --currency=usd --source=tok_visa
```

All commands support making live requests with the `--live` flag.

To see what actions you can make, use the `help` command on any resource:

```
$ stripe charges --help
```

## Available commands

Run the `resources` command for an up-to-date list of resources:

```sh
$ stripe resources
```
