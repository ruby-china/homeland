## Contribute Guide

## Requirements

- Ruby 3.1 +
- [Docker](https://docs.docker.com/get-docker/) & [Docker-Compose](https://docs.docker.com/compose)

## Install in development

### Mac OS X, use Homebrew

```bash
$ brew install redis postgresql imagemagick gs
```

### Ubuntu

```bash
$ sudo apt-get install postgresql postgresql-contrib redis-server imagemagick ghostscript libpq-dev
```

```bash
$ git clone https://github.com/ruby-china/homeland.git
$ cd homeland
$ docker-compose up

# Session 1:
$ rails db:create
$ rails db:migrate
$ yarn start

# Session 2:
$ rails s
```

## Testing

```bash
$ rails test
```

### Test the real GitHub sign-in flow locally

`OmniAuth.config.add_mock` skips the real redirect and callback. To exercise the full OmniAuth GitHub flow without registering a GitHub OAuth app, point Homeland at [Mockatoo](https://github.com/mockatoo/examples), a hosted mock OAuth provider:

```bash
github_api_key=mockatoo \
github_api_secret=mockatoo-secret \
MOCKATOO_URL=https://app.mockatoo.globalunderdog.com \
rails s
```

Then click "Sign in with GitHub". The `MOCKATOO_URL` override only applies outside production, and only when the variable is set. Without it, Homeland talks to GitHub as before.

## Troubleshooting

- On macOS ARM, you may casue an crash error when running `rails s`, just we Webrick instead of Puma.

  ```bash
  $ rails s -u webrick
  ```
