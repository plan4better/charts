# plan4better/charts

> **The GOAT Helm chart has moved.** Since chart version 0.5.1 it has been developed and released in the GOAT repository, under [`deploy/helm/goat`](https://github.com/plan4better/goat/tree/main/deploy/helm/goat). This repository holds the chart as it was at version 0.5.1 and is no longer updated.

## Where things are now

| | |
|---|---|
| Chart source, values and upgrade notes | [`deploy/helm/goat`](https://github.com/plan4better/goat/tree/main/deploy/helm/goat) in plan4better/goat |
| Installation guide | [Kubernetes (Helm)](https://goat.plan4better.de/docs/self_hosting/kubernetes) in the GOAT documentation |
| Published chart versions | [`charts/goat`](https://github.com/plan4better/goat/pkgs/container/charts%2Fgoat) on GitHub Container Registry |
| Issues and pull requests | [plan4better/goat](https://github.com/plan4better/goat) |

The chart's address is unchanged:

```sh
helm install goat oci://ghcr.io/plan4better/charts/goat \
  --namespace goat --create-namespace \
  --values your-values.yaml
```

## Chart versions released from this repository

Versions up to 0.5.1 were released from here, by tags named `goat-<version>`. They stay available at the address above and are signed with [Sigstore cosign](https://github.com/sigstore/cosign) by this repository's release workflow:

```sh
cosign verify ghcr.io/plan4better/charts/goat:<version> \
  --certificate-identity-regexp '^https://github.com/plan4better/charts/.github/workflows/release.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Later versions are signed by the GOAT repository's workflow; its [Helm README](https://github.com/plan4better/goat/blob/main/deploy/helm/README.md) has the command.

## License

Each chart inherits the license of the application it deploys. See per-chart `LICENSE` or `Chart.yaml` for specifics. Repository tooling (workflows, scripts) is EUPL-1.2.
