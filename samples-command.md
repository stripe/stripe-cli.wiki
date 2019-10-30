With [Stripe Samples](https://stripe.dev/samples), you can experience fully-functional sample Stripe integrations covering different integration styles, languages, and frameworks. The CLI supports downloading and configuring specific samples locally, letting you quickly get up-and-running with a sample.

To see a list of samples supported by your version of the CLI, run:

```sh
$ stripe samples list
```

To create a new sample locally, select one of the samples from the list and run:

```sh
$ stripe samples create <name>
```

The CLI will configure the sample with the API key used after logging in as well the webhook signing secret from running the `listen` command.