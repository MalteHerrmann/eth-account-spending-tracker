# Accounts Spending Tracker

This repository contains a simple TS script to check the most recent Ethereum payments an account has made.
It's possible to get either:

- The last X transactions the account has sent successfully.
- All transactions from the last X days.

## Usage

```shell
npm start -- \
  --address ... \
  --count 20
```

or

```shell
npm start -- \
  --address ... \
  --days 30
```

It's also possible to pass the `--verbose` flag to get the individual transactions listed.

