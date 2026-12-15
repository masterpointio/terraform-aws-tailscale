# Changelog

## [3.0.2](https://github.com/masterpointio/terraform-aws-tailscale/compare/v3.0.1...v3.0.2) (2026-12-15)


### Bug Fixes

* **ci:** run lint and tf-test on pull_request ([#116](https://github.com/masterpointio/terraform-aws-tailscale/issues/116)) ([127ae05](https://github.com/masterpointio/terraform-aws-tailscale/commit/127ae050c1e4e06d41c48645cc8013b16cac6bbb))

## [3.0.1](https://github.com/masterpointio/terraform-aws-tailscale/compare/v3.0.0...v3.0.1) (2026-10-31)


### Bug Fixes

* require Terraform &gt;= 1.5 ([#110](https://github.com/masterpointio/terraform-aws-tailscale/issues/110)) ([d832f3c](https://github.com/masterpointio/terraform-aws-tailscale/commit/d832f3c46d7ebdb3425af3559276adf3037072a8))

## [3.0.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v2.1.0...v3.0.0) (2026-09-03)


### ⚠ BREAKING CHANGES

* support oauth client for the authkey ([#89](https://github.com/masterpointio/terraform-aws-tailscale/issues/89))

### Features

* add permissions_boundary variable for the subnet router role ([#108](https://github.com/masterpointio/terraform-aws-tailscale/issues/108)) ([79dffb6](https://github.com/masterpointio/terraform-aws-tailscale/commit/79dffb6c815baf8528efd1bb81399e4703a5f204))
* support oauth client for the authkey ([#89](https://github.com/masterpointio/terraform-aws-tailscale/issues/89)) ([8c015d5](https://github.com/masterpointio/terraform-aws-tailscale/commit/8c015d59a89e6d59d16b01a25ceb13bd6138641a))


### Bug Fixes

* Fix default variable ([#92](https://github.com/masterpointio/terraform-aws-tailscale/issues/92)) ([c84ae5e](https://github.com/masterpointio/terraform-aws-tailscale/commit/c84ae5e1f269c39d766b640bdcda8f6d7f6c90a3))
* pin GitHub Actions to commit SHAs (INT-326) ([#98](https://github.com/masterpointio/terraform-aws-tailscale/issues/98)) ([70fc124](https://github.com/masterpointio/terraform-aws-tailscale/commit/70fc1245bc81a0c7bc68f31df30ebab62fc0d0b1))

### Upgrading from 2.x

`ephemeral`, `expiry`, `preauthorized` and `reusable` are replaced by a single
`authkey_config` object, which selects **either** a tailnet key (2.x behavior) or a new
OAuth client. Exactly one branch must be set. The `tailscale` provider floor moves to
`>= 0.20.0`, so run `tofu init -upgrade`. `userdata.sh.tmpl` is unchanged — no changes
are needed to any user data script.

Note that the fields *inside* a branch are not `optional()`: selecting
`tailscale_tailnet_key` means supplying all five of its fields, even ones you previously
left at their defaults.

#### Option 1 — keep using a tailnet key

Before (2.1.0):

```hcl
module "tailscale" {
  source  = "masterpointio/tailscale/aws"
  version = "2.1.0"

  vpc_id           = module.vpc.vpc_id
  subnet_ids       = module.subnets.private_subnet_ids
  advertise_routes = [module.vpc.vpc_cidr_block]

  ephemeral = true
}
```

After (3.0.0):

```hcl
module "tailscale" {
  source  = "masterpointio/tailscale/aws"
  version = "3.0.0"

  vpc_id           = module.vpc.vpc_id
  subnet_ids       = module.subnets.private_subnet_ids
  advertise_routes = [module.vpc.vpc_cidr_block]

  authkey_config = {
    tailscale_tailnet_key = {
      description   = ""      # "" matches a key created by 2.x; the module default
      ephemeral     = true    #   is "Subnet Router", which forces key replacement
      expiry        = 7776000 # ← implicit defaults in 2.x, now mandatory
      preauthorized = true
      reusable      = true
    }
  }
}
```

The `count` added to `tailscale_tailnet_key.default` moves its address to
`tailscale_tailnet_key.default[0]`. Run `tofu state mv` if you want to keep the
existing key; otherwise it is replaced, which rotates the key without disconnecting
the running subnet router.

#### Option 2 — switch to an OAuth client

An OAuth client secret does not expire, so the node can register at any point in the
future. This removes a failure mode in 2.x: a tailnet key expires after `expiry`
(90 days by default) and is only refreshed by an apply, so an instance replaced after
the key lapsed would boot, pass health checks, and silently never join the tailnet.

The trade-off is that the secret in user data no longer expires and carries the API
scopes below, and the `ephemeral` / `expiry` / `preauthorized` / `reusable` controls
have no equivalent.

```hcl
module "tailscale" {
  source  = "masterpointio/tailscale/aws"
  version = "3.0.0"

  vpc_id           = module.vpc.vpc_id
  subnet_ids       = module.subnets.private_subnet_ids
  advertise_routes = [module.vpc.vpc_cidr_block]

  authkey_config = {
    tailscale_oauth_client = {
      description = "Subnet Router"
      scopes      = ["auth_keys", "devices:core", "devices:routes", "dns"]
    }
  }
}
```

Those four scopes are the enforced minimum. This option also requires that the
credentials configured on the `tailscale` provider are permitted to create OAuth
clients, and that your tailnet ACL lets the client own the module's tags.

## [2.1.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v2.0.0...v2.1.0) (2026-02-20)


### Features

* support Tailscale set flags ([#87](https://github.com/masterpointio/terraform-aws-tailscale/issues/87)) ([45ba2e7](https://github.com/masterpointio/terraform-aws-tailscale/commit/45ba2e79d32f5081b76b620673a8be74dbf7012a))

## [2.0.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.11.0...v2.0.0) (2026-01-06)


### ⚠ BREAKING CHANGES

* safe rpm lock handling + AWS provider bump ([#82](https://github.com/masterpointio/terraform-aws-tailscale/issues/82))

### Bug Fixes

* safe rpm lock handling + AWS provider bump ([#82](https://github.com/masterpointio/terraform-aws-tailscale/issues/82)) ([ce80388](https://github.com/masterpointio/terraform-aws-tailscale/commit/ce8038849d00d97e2da270b6153aa979a777299d))

## [1.9.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.8.0...v1.9.0) (2025-08-21)


### Features

* add basic tests for local variables ([#65](https://github.com/masterpointio/terraform-aws-tailscale/issues/65)) ([75fd25c](https://github.com/masterpointio/terraform-aws-tailscale/commit/75fd25c889bc949cad71f137f8b0c024107f0670))


### Bug Fixes

* enable multiple replicas for subnet router ([#69](https://github.com/masterpointio/terraform-aws-tailscale/issues/69)) ([190b644](https://github.com/masterpointio/terraform-aws-tailscale/commit/190b644762b5a7ecdc9a894f322a8bcfa4db1ff0))

## [1.8.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.7.0...v1.8.0) (2025-05-22)


### Features

* Expose the "architecture" variable ([#58](https://github.com/masterpointio/terraform-aws-tailscale/issues/58)) ([8662e72](https://github.com/masterpointio/terraform-aws-tailscale/commit/8662e722bccd056a64fa720ba2fecbec7f5bb51d))

## [1.7.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.6.0...v1.7.0) (2025-05-16)


### Features

* allow configuring additional security group rules ([#56](https://github.com/masterpointio/terraform-aws-tailscale/issues/56)) ([e854ea0](https://github.com/masterpointio/terraform-aws-tailscale/commit/e854ea03f2fe100ed9a4e6de7ece462dccc9c485))

## [1.6.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.5.1...v1.6.0) (2025-01-06)


### Features

* enable log rotation + install CW Agent ([#48](https://github.com/masterpointio/terraform-aws-tailscale/issues/48)) ([560774b](https://github.com/masterpointio/terraform-aws-tailscale/commit/560774b0c2a4e5a0a4bcdc06d4c060dd16db4678))

## [1.5.1](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.5.0...v1.5.1) (2024-11-25)


### Bug Fixes

* avoid RPM lock issue ([#44](https://github.com/masterpointio/terraform-aws-tailscale/issues/44)) ([30b0aca](https://github.com/masterpointio/terraform-aws-tailscale/commit/30b0acaba65aa95bee257cb46b76ddc7d8071a1b))

## [1.5.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.4.0...v1.5.0) (2024-11-21)


### Features

* support AWS SSM tailscaled state ([#41](https://github.com/masterpointio/terraform-aws-tailscale/issues/41)) ([4e9ef78](https://github.com/masterpointio/terraform-aws-tailscale/commit/4e9ef782a5e2f6460c9150e78972bb7e8560dd52))

## [1.4.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/v1.3.0...v1.4.0) (2024-08-20)


### Features

* support extra arguments ([#28](https://github.com/masterpointio/terraform-aws-tailscale/issues/28)) ([6ff5059](https://github.com/masterpointio/terraform-aws-tailscale/commit/6ff5059a5c4a1efa0b3c81b6f92a42ee5f165e3d))

## [1.3.0](https://github.com/masterpointio/terraform-aws-tailscale/compare/1.2.0...v1.3.0) (2024-08-13)


### Features

* adds conventional-title lint check ([73abd18](https://github.com/masterpointio/terraform-aws-tailscale/commit/73abd184189ce062cba882d79ab10b183a1f117c))
* adds release-please for automated releases ([c08d7bb](https://github.com/masterpointio/terraform-aws-tailscale/commit/c08d7bbdffba9038e4e111e984dfbe2e78e1512c))
* allow configuring router as an exit node ([#24](https://github.com/masterpointio/terraform-aws-tailscale/issues/24)) ([3c30878](https://github.com/masterpointio/terraform-aws-tailscale/commit/3c30878166fc694c27cd77ace3879e2a19168556))


### Bug Fixes

* update to use kebab-case name ([f8006ff](https://github.com/masterpointio/terraform-aws-tailscale/commit/f8006ff056060edab3c2b311b014b548156d6204))
