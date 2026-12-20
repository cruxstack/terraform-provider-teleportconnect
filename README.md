# terraform-provider-teleportconnect

A Terraform provider for Teleport-brokered access to databases and SSH hosts:
short-lived database certificates, database tunnels and SSH tunnels, without
`tsh`, `jq` or `bash` on the machine running Terraform.

## Features

- Certificates and tunnels are ephemeral resources, so keys never reach state
- Joins from CI with GitHub, GitLab, Kubernetes or Spacelift, no `tbot` needed
- Signs in with a local `tsh` profile, an identity file or inline identity data
- Finds databases and nodes by name or labels
- Works behind L7 load balancers with the ALPN connection upgrade
- In-process equivalents of `tsh db login`, `tsh proxy db` and `tsh ssh -L`

## Install

```hcl
terraform {
  required_version = ">= 1.12.0"
  required_providers {
    teleportconnect = {
      source  = "cruxstack/teleportconnect"
      version = "~> 0.3"
    }
  }
}

provider "teleportconnect" {
  proxy_address     = "teleport.example.com:443"
  use_local_profile = true
}
```

Requires Terraform 1.12 or later, for ephemeral resources, and a Teleport
cluster v15 or later. The provider's role must read `db_server` and `node`
resources and issue certificates for the target databases and nodes; see the
[Teleport RBAC guide](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/teleport-rbac).

## Quickstart

### Authentication

Exactly one authentication method must be configured:

| Attribute                    | Description                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| `use_local_profile`          | Reuse the local `~/.tsh` profile for `proxy_address` (mirrors `tsh login`).                     |
| `identity_file_path`         | Path to an identity file produced by `tctl auth sign` or `tbot`.                                |
| `identity_file_data`         | Inline identity file contents (PEM bundle). Marked sensitive.                                   |
| `join_method` + `join_token` | Delegated Machine ID join for CI — the provider joins the cluster in-process, no `tbot` needed. |

### CI join with Machine ID

For non-interactive runners, set `join_method` + `join_token`. The provider
fetches the platform's OIDC/JWT identity token and joins the cluster in-process
— no `tbot` sidecar and no identity file to manage:

```hcl
provider "teleportconnect" {
  proxy_address = "teleport.example.com:443"
  join_method   = "github" # github | gitlab | kubernetes | spacelift
  join_token    = "teleportconnect-ci"
}
```

Supported methods: `github`, `gitlab`, `kubernetes`, `spacelift`. For GitHub
Actions, the only extra requirement is `permissions: id-token: write` on the
job. See the [CI usage guide](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/ci) and the
[join methods guide](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/join-methods) for per-platform setup.

### Issue a database certificate

```hcl
data "teleportconnect_database" "main" {
  name = "mycorp-postgres"
}

ephemeral "teleportconnect_db_certificate" "main" {
  database = data.teleportconnect_database.main.matched_name
  db_user  = "readonly"
  db_name  = "appdb"
}
```

### Open a database tunnel

```hcl
ephemeral "teleportconnect_db_tunnel" "main" {
  database = data.teleportconnect_database.main.matched_name
  db_user  = "readonly"
  db_name  = "appdb"
}

provider "postgresql" {
  host     = ephemeral.teleportconnect_db_tunnel.main.local_host
  port     = ephemeral.teleportconnect_db_tunnel.main.local_port
  database = "appdb"
  username = "readonly"
  sslmode  = "disable" # the tunnel terminates TLS to Teleport for you
}
```

### Open an SSH tunnel

```hcl
data "teleportconnect_node" "bastion" {
  labels = { role = "bastion" }
}

ephemeral "teleportconnect_ssh_tunnel" "db" {
  gateway_node = data.teleportconnect_node.bastion.matched_hostname
  ssh_login    = "ec2-user"
  target_host  = "internal-db.vpc.local"
  target_port  = 5432
}
```

## Documentation

The [registry docs](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs) cover every resource and
data source, and [`examples/`](examples) has runnable configurations.

| This provider                              | `tsh` equivalent                     |
| ------------------------------------------ | ------------------------------------ |
| `ephemeral.teleportconnect_db_certificate` | `tsh db login` + `tsh db config`     |
| `ephemeral.teleportconnect_db_tunnel`      | `tsh proxy db --tunnel`              |
| `ephemeral.teleportconnect_ssh_tunnel`     | `tsh ssh -N -L LOCAL:TARGET GATEWAY` |
| `data.teleportconnect_database`            | `tsh db ls`                          |
| `data.teleportconnect_node`                | `tsh ls`                             |
| `data.teleportconnect_cluster`             | `tsh status` (cluster info + CA)     |

Guides:

- [Authentication](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/authentication)
- [CI usage](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/ci)
- [Join methods](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/join-methods)
- [ALPN connection upgrade](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/alpn-conn-upgrade)
- [Teleport RBAC](https://registry.terraform.io/providers/cruxstack/teleportconnect/latest/docs/guides/teleport-rbac)

## Development

Requires Go (version in `go.mod`), Terraform 1.12 or later, and `golangci-lint`
for `make lint`.

```sh
make build          # build the provider binary
make install        # install into the Go bin for dev_overrides
make fmt            # format
make lint           # golangci-lint run
make vet            # go vet ./...
make test           # unit tests, no network or cluster
make testacc        # acceptance tests against a live cluster (TF_ACC=1)
make testacc-local  # start a local single-node cluster, test, tear it down
make docs           # regenerate docs/ from the schema, examples and templates
```

The local cluster for `make testacc-local` lives in
[`test/integration/`](test/integration); its README has the bootstrap steps.

## License

Apache-2.0. See [LICENSE](LICENSE).
