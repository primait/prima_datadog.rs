# ⚠️ This library has moved

**Development continues at [primait/prima-datadog-rs](https://github.com/primait/prima-datadog-rs).**
New releases are published to Prima's internal `developer-platform-crates`
Artifactory registry. Please migrate from crates.io.

**[Follow the migration instructions](#migrating-to-artifactory)** |
[Migration announcement](https://prima.slack.com/archives/C010MP6FATE/p1796902356594489)

# Prima Datadog

[![Build Status](https://drone-1.prima.it/api/badges/primait/prima_datadog.rs/status.svg)](https://drone-1.prima.it/primait/prima_datadog.rs)

This is an opinionated library to share code and approach to Datadog logging in prima.it

## Migrating to Artifactory

1. Follow the [new library's installation instructions](https://github.com/primait/prima-datadog-rs)
   and [local token guide](https://backstage.helloprima.com/docs/default/Component/alexandria/operational-guides/developer-experience/artifactory-local-development-token/).
2. Replace the crates.io dependency with the Artifactory package. For example:

   ```toml
   prima_datadog = { version = "0.9.2", registry = "developer-platform-crates" }
   ```

   The Rust import remains `prima_datadog`. Preserve any features and other
   dependency options, and check the new library for newer published versions
   and compatibility changes.
3. Update the lockfile and configure registry credentials for CI, deployment
   builds, and local development. Follow the
   [Dependabot guide](https://backstage.helloprima.com/docs/default/Component/alexandria/operational-guides/developer-experience/github/dependabot-configuration/)
   for its separate authentication requirements. Check transitive dependencies
   too: keeping both registry versions can split the process-wide Datadog client.
   Run the relevant tests.

### Optional prompt for a coding assistant

```text
Migrate this project from crates.io prima_datadog to prima_datadog from the
developer-platform-crates Artifactory registry. Use the installation guide at
https://github.com/primait/prima-datadog-rs and the Prima local token and
Dependabot guides linked from the old README. Preserve Rust imports, features,
and behavior; check for transitive copies from different registries that could
split the process-wide Datadog client. Check versions, lockfiles, CI,
deployment builds, and local setup. Never commit real tokens. Run relevant
checks and report anything you cannot verify.
```

The [docs.rs documentation](https://docs.rs/prima_datadog) describes the
previously published crates.io version.

❕ Please note that `prima_datadog.rs` uses [`dogstatsd`](https://docs.rs/dogstatsd/latest/dogstatsd/), which means metrics will be sent using the **UDP** protocol, so you'll need to specify a full address with both IP and port (the default one is `8125`, but note that the library won't provide it for you). You can find more information on the [official Datadog documentation](https://docs.datadoghq.com/developers/dogstatsd/).
A full URL might then be `10.1.2.3:8125`.
