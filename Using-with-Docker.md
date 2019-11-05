As Docker containers are ephemeral, `stripe-cli login` cannot be used without volumes. Use `--api-key` instead:

```sh
docker run --rm -it stripe/stripe-cli --api-key my-secret-stripe-key listen --forward-to=localhost:5000/hooks
```
