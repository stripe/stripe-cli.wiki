Stripe CLI is available for macOS, Windows, and Linux for Debian, Ubuntu, RedHat, and CentOS. Use the instructions below to install on your preferred platform.

### macOS

_homebrew:_

Run:

```sh
$ brew install stripe/stripe-cli/stripe
```

### Linux

_Debian/Ubuntu-based distributions_:

1. Add Bintray's GPG key to the apt sources keyring:

```sh
$ sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net:80 --recv-keys 379CE192D401AB61
```

2. Add stripe-cli's apt repository to the apt sources list:

```sh
$ echo "deb https://dl.bintray.com/stripe/stripe-cli-deb stable main" | sudo tee -a /etc/apt/sources.list
```

3. Update the package list:

```sh
$ sudo apt-get update
```

4. Install the CLI:

```sh
$ sudo apt-get install stripe
```

_RedHat/CentOS-based distributions:_

1. Add stripe-cli's yum repository to the yum sources list:

```sh
$ wget https://bintray.com/stripe/stripe-cli-rpm/rpm -O bintray-stripe-stripe-cli-rpm.repo && sudo mv bintray-stripe-stripe-cli-rpm.repo /etc/yum.repos.d/
```

2. Update the package list:

```sh
$ sudo yum update
```

3. Install the CLI:

```sh
$ sudo yum install stripe
```

### Windows

_scoop:_

1. Run:

```sh
$ scoop bucket add stripe https://github.com/stripe/scoop-stripe-cli.git
```

2. Run

```sh
$ scoop install stripe
```

### Docker

The CLI is also available as a Docker image: [`stripe/stripe-cli`](https://hub.docker.com/r/stripe/stripe-cli).

```sh
$ docker run --rm -it stripe/stripe-cli version
stripe version x.y.z (beta)
```