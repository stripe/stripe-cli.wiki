This page gives you the overview of the supported commands in the Stripe CLI:

| Area | Command | Description  |
|:-----|:----- |:-----|
| Stripe | |
| | [`login`](login-command#)| Login to your Stripe account
| | [`logs`](logs-tail-command#) | Interact with Stripe request logs
| | [`status`](status-command#) | Check the status of the Stripe API
| | [`open`](open-command#) | Quickly open Stripe pages
| | [`fixtures`](fixtures-command) |
| Webhooks | |
| | [`listen`](listen-command#) |  Listen for webhook events
| | [`trigger`](trigger-command#) |  Trigger test webhook events to fire
| Resources & HTTP | |
| | [`delete`](http-(get,-post-&-delete)-commands#)|  Quickly retrieve resources from Stripe
| | [`get`](http-(get,-post-&-delete)-commands#)|  Quickly retrieve resources from Stripe
| | [`post`](http-(get,-post-&-delete)-commands#)| Quickly retrieve resources from Stripe
| | [`resources`](resource-commands#)|  To see more resource commands, run `stripe resources help`
| Other | |
| | [`completion`](completion-commands#)| Generate bash and zsh completion scripts
| | [`config`](config-command#) | Manually change the config values for the CLI
| | [`feedback`](feedback-commands#)| Provide us with feedback on the CLI
| | [`help`](help-commands#)| Help about any command
| | [`samples`](samples-command#) | Sample integrations built by Stripe
| | [`version`](help-commands#)| Get the version of the Stripe CLI

Use "stripe [command] --help" for more information about a command.


## Flags
```
      --api-key string        Your API key to use for the command
      --color string          turn on/off color output (on, off, auto)
      --config string         config file (default is
                              $HOME/.config/stripe/config.toml)
      --device-name string    device name
  -h, --help                  help for stripe
      --log-level string      log level (debug, info, warn, error) (default
                              "info")
  -p, --project-name string   the project name to read from for config
                              (default "default")
  -v, --version               Get the version of the Stripe CLI
```