# Contributing

Start in [Discussions](https://github.com/erp4us-org/erp4us/discussions) with a question or example, or choose a focused issue. No programming experience is required. Use English for project materials and fictional or anonymized examples. Identify the affected repository and check existing work before starting. For implementation submit focused PRs, describe verification and limitations, and sign off each contribution commit with `git commit -s` under [DCO 1.1](https://developercertificate.org/). First-party project materials use Apache-2.0. Follow the [Code of Conduct](CODE_OF_CONDUCT.md) and any local repository instructions.

## Engineering standards

Use the [canonical engineering standards at the reviewed application revision](https://github.com/erp4us-org/erp4us/blob/ffe1fd2d1e48d82ab5b68810d0127dd2dbdd76fd/docs/engineering/README.md). Apply the principles, dependency and security policy, review checklist and Definition of Done to templates, policies and automation. Run `python3 scripts/check.py` locally, the same command as CI, and preview changed templates. This repository does not copy application standards or run application-specific tooling. When updating the pin, review the upstream changes and keep the local checks passing.
