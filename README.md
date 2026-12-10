# Pathly CI gate demo

[![Checkout verified by Pathly](https://pathlyhq.com/api/v1/badge/pathlyhq.com.svg)](https://pathlyhq.com/en?src=badge&utm_source=github-readme&utm_medium=readme&utm_campaign=pathly-ci-gate-demo)

**See also:** [AttackScout](https://attackscout.com/?utm_source=github-readme&utm_medium=readme&utm_campaign=pathly-ci-gate-demo), a free external security audit of any website.

A pull request that breaks the user path turns the build red.

**Guides:** [Pathly with GitHub Actions](https://pathlyhq.com/en/developers/github-actions?utm_source=github&utm_medium=readme&utm_campaign=pathly-ci-gate-demo) · [Try a Flow on your own site, no account needed](https://pathlyhq.com/en/try-flow?utm_source=github&utm_medium=readme&utm_campaign=pathly-ci-gate-demo)

1. Record a Flow on [pathlyhq.com/try-flow](https://pathlyhq.com/en/try-flow?utm_source=github&utm_medium=readme&utm_campaign=pathly-ci-gate-demo) and keep it.
2. Create an API token in Pathly (Settings → Tech → Integrations) and add it as the repository secret `PATHLY_API_TOKEN`.
3. Add the Flow id as the repository variable `PATHLY_FLOW_ID`.
4. Push: the `Pathly gate` job runs the Flow and fails if it is not `ok`.

Pathly watches the path. Ping if it's up. Flow if a user can walk it. Chain if the services behind it hold.
