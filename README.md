# Terraform Provider for SecObserve

Manages the configuration of a [SecObserve](https://github.com/SecObserve/SecObserve)
instance with Terraform: products, product groups, branches, services,
memberships, authorization groups, rules, API import configurations and license
policies.

Runtime data — observations, license components, scan results, metrics, VEX
documents — is deliberately out of scope. That belongs in the CI/CD pipeline
that runs the scanners, not in Terraform state.

Built against SecObserve **1.59.1**.

## Status

All four phases are implemented. Every resource supports `terraform import`
and the `import { }` config block.

**List resources** (`terraform query`, Terraform 1.14+), for bulk-importing an
existing instance with `terraform query -generate-config-out=generated.tf`:
`secobserve_product_group`, `secobserve_product`, `secobserve_user`,
`secobserve_authorization_group`, `secobserve_general_rule`,
`secobserve_license_group`, `secobserve_license_policy`, and per product
`secobserve_branch`, `secobserve_service`, `secobserve_api_configuration`,
`secobserve_product_rule`. Generated product and product group configuration
lacks `security_gate` and `repository_branch_housekeeping`, and sensitive
values come out as null; add both before the first apply. Terraform stops
after 100 results per `list` block unless you set `limit`. See
[docs/design/list-resources.md](docs/design/list-resources.md).

**Resources:**

| Phase | Resources |
|---|---|
| 1 — core products | `secobserve_product_group`, `secobserve_product`, `secobserve_branch`, `secobserve_service`, `secobserve_product_member`, `secobserve_product_authorization_group_member`, `secobserve_product_api_token` |
| 2 — access control & settings | `secobserve_user`, `secobserve_authorization_group`, `secobserve_authorization_group_member`, `secobserve_settings` |
| 3 — rules & API import | `secobserve_general_rule`, `secobserve_product_rule`, `secobserve_api_configuration` |
| 4 — license management | `secobserve_license_group`, `secobserve_license_group_member`, `secobserve_license_group_authorization_group_member`, `secobserve_license_policy`, `secobserve_license_policy_item`, `secobserve_license_policy_member`, `secobserve_license_policy_authorization_group_member` |

**Data sources:** `secobserve_product`, `secobserve_product_group`,
`secobserve_branch`, `secobserve_service`, `secobserve_parser`,
`secobserve_parsers`, `secobserve_user`, `secobserve_authorization_group`,
`secobserve_periodic_tasks`, `secobserve_license`, `secobserve_license_group`,
`secobserve_license_policy`, `secobserve_vex_counter`.

Registry publishing is not yet set up; see [CONTRIBUTING.md](CONTRIBUTING.md)
for local development via `dev_overrides`.

### Things worth knowing

- `security_gate` and `repository_branch_housekeeping` are real Terraform
  blocks that model tri-state inheritance through block *presence*, not a
  separate flag: omit the block entirely to inherit from the product group
  or the instance settings (both default to active); write the block (even
  empty) to activate the feature, with `active = false` inside as the
  explicit way to switch it off instead. `risk_acceptance_expiry_active`
  is a plain tri-state boolean attribute, unrelated to this pattern. If a
  product belongs to a product group, the group's explicit block always
  overrides the product's own, not the other way round — see
  `docs/design/api-quirks.md`.
- A `security_gate` threshold of `0` is rejected: SecObserve treats it as
  "not set" and substitutes its own default, so the value would never take
  effect. Use a large number such as `99999` to ignore a severity.
- `issue_tracker_api_key` is stored in Terraform state. It cannot be
  write-only, because SecObserve's all-or-none rule over the issue tracker
  fields means every update has to resend it.
- A product API token's secret is returned once, at creation. It lives in
  state, any change to the resource issues a new one, and an imported token
  has no secret at all.
- `secobserve_product_api_token` also accepts a product group id in `product`,
  giving the token its role on every product in the group.
- Whoever creates a product becomes an `Owner` member of it. Since Terraform
  creates products as the provider's identity, that membership exists outside
  Terraform.
- The `secobserve_license_group` list resource also returns the ScanCode
  LicenseDB groups that SecObserve maintains itself. If you import them,
  removing them from the configuration or running `terraform destroy` deletes
  them in SecObserve. Drop their generated blocks unless you mean to manage them.

`docs/design/api-quirks.md` explains the upstream behaviours these follow from,
with references to the SecObserve source.

## Requirements

- Terraform 1.11 or newer (`secobserve_api_configuration.test_connection` is a
  write-only attribute). `terraform query` needs 1.14.
- Go 1.25 to build from source.
- A SecObserve **superuser** user API token. SecObserve filters list responses
  for non-superusers and rejects writes to users, general rules, settings and
  periodic tasks; with a non-superuser token resources appear to drift on every
  plan. The provider warns at configure time if the token is not a superuser's.

## Usage

```hcl
terraform {
  required_providers {
    secobserve = {
      source = "pflege-de-labs/secobserve"
    }
  }
}

provider "secobserve" {
  # or SECOBSERVE_BASE_URL / SECOBSERVE_API_TOKEN
  base_url  = "https://secobserve-backend.example.com"
  api_token = var.secobserve_api_token
}

data "secobserve_parser" "dependency_track" {
  name = "Dependency Track"
}
```

Note that `base_url` is the SecObserve **backend**, not the frontend.

### Obtaining an API token

The token endpoint takes a username and password in the request body and
ignores the `Authorization` header, so this is a one-off bootstrap step that
the provider cannot perform for itself:

```console
curl -X POST "$SECOBSERVE_BASE_URL/api/authentication/create_user_api_token/" \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"...","name":"terraform"}'
```

## OIDC deployments

Both OIDC and local users are supported, but on an OIDC instance SecObserve
owns part of the user model and will overwrite Terraform:

- Membership of an authorization group that has `oidc_group` set is **deleted
  at the member's next login** by SecObserve's group synchronisation. Manage
  those memberships in the identity provider; the provider warns if you try.
- For OIDC users, `email`, `full_name`, `first_name` and `last_name` are
  overwritten from the token claims on every login. `is_active`,
  `is_superuser` and `is_external` remain safely manageable.
- Use the `secobserve_user` data source to *reference* OIDC-provisioned users
  instead of declaring them as resources.

`docs/design/api-quirks.md` documents these behaviours with references to the
upstream source.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). In short:

```console
make up                        # containerized SecObserve + API token
eval "$(./test/bootstrap.sh)"
make test                      # unit tests
make testacc                   # acceptance tests
make down
```

## License

Mozilla Public License 2.0.
