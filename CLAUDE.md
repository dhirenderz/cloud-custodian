# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Is Cloud Custodian

Cloud Custodian is a CNCF rules engine for managing public cloud accounts and resources (AWS, Azure, GCP, Kubernetes, OpenStack). Users write YAML policies that select resources via **filters** and operate on them via **actions**. The `custodian` CLI entry point lives in `c7n/cli.py`.

## Commands

### Installation

```bash
# Venv-based (legacy)
make install                    # creates venv + installs requirements-dev.txt

# Poetry-based (preferred)
poetry install                  # installs root c7n package
make install-poetry             # installs root + all tools/c7n_* packages
```

### Running Tests

```bash
# Run all tests (parallel via xdist)
. test.env && poetry run pytest -n auto tests tools

# Run a single test file
. test.env && poetry run pytest tests/test_ec2.py

# Run a single test by name
. test.env && poetry run pytest tests/test_ec2.py::TestEc2::test_instance_filter

# Run with tox (py38 by default)
make test

# Functional tests against real AWS (requires real credentials)
make ftest                      # C7N_FUNCTIONAL=yes

# Terraform integration tests
make ttest
```

`test.env` sets fake AWS/Azure/GCP credentials so unit tests never hit real APIs.

### Linting

```bash
make lint                       # flake8 c7n tests tools
```

Flake8 config is in `tox.ini`: max line length 100, ignored rules E128, E401, W503, W504, E741, E275.

### Security Analysis

```bash
make analyzer-bandit
make analyzer-semgrep
```

### Docs

```bash
make sphinx                     # builds HTML docs via Sphinx
```

## Architecture

### Plugin Registry Pattern

Everything extensible — resource types, filters, actions, providers — registers into a `PluginRegistry` (`c7n/registry.py`). Registration is typically done with a class decorator:

```python
@EC2.filter_registry.register('my-filter')
class MyFilter(Filter):
    ...
```

The three core registries on every resource manager are `filter_registry`, `action_registry`, and the provider-level `resources` registry.

### Policy Execution Flow

1. YAML policy loaded by `PolicyLoader` (`c7n/loader.py`) → validated against JSON schema (`c7n/schema.py`)
2. Each policy selects a `ResourceManager` subclass by `resource:` type string
3. `ResourceManager.resources()` queries the cloud API for all resources of that type
4. Filters are applied in sequence — each filter returns the subset of resources that match
5. Actions run on the surviving resources

### Key Base Classes

| Class | File | Purpose |
|---|---|---|
| `ResourceManager` | `c7n/manager.py` | Base for all resource types; owns `filter_registry` and `action_registry` |
| `Filter` / `ValueFilter` | `c7n/filters/core.py` | Base filter; `ValueFilter` adds JMESPath key matching |
| `Action` / `BaseAction` | `c7n/actions/core.py` | Base action |
| `Provider` | `c7n/provider.py` | Cloud provider abstraction; registered in `clouds` PluginRegistry |

### Repository Layout

```
c7n/                    # Core package (AWS is the default provider)
  resources/            # ~100 AWS resource type managers
  filters/              # Shared filter implementations (core, vpc, metrics, iam, …)
  actions/              # Shared action implementations (notify, tag, autoscale, …)
  policy.py             # Policy and PolicyCollection
  query.py              # QueryResourceManager and ChildResourceManager helpers
  schema.py             # JSON schema generation and validation
  testing.py            # PyTestUtils / CustodianTestCore base test helpers

tests/                  # AWS unit tests; mirrors c7n/resources/ naming (test_ec2.py, …)
  zpill.py              # Placebo integration for recording/replaying AWS API calls
  data/                 # Placebo cassette directories per test

tools/
  c7n_azure/            # Azure provider (independent Poetry package)
  c7n_gcp/              # GCP provider
  c7n_kube/             # Kubernetes provider
  c7n_openstack/        # OpenStack provider
  c7n_org/              # Multi-account/subscription orchestration
  c7n_mailer/           # Notification delivery (SES, Slack, …)
  c7n_terraform/        # Terraform state integration
  c7n_policystream/     # CloudTrail-based real-time policy execution
  c7n_trailcreator/     # Retroactive resource tagging from CloudTrail
  c7n_logexporter/      # CloudWatch Logs export
  c7n_awscc/            # AWS Cloud Control API provider
  dev/poetrypkg.py      # Tooling to keep Poetry + setup.py in sync
```

Each `tools/c7n_*` package is an independent Poetry project with its own `pyproject.toml`, tests directory, and generated `setup.py` / `requirements.txt`.

### AWS Resource Manager Pattern

AWS resource managers (in `c7n/resources/`) typically inherit from `QueryResourceManager` (`c7n/query.py`), which auto-implements `resources()` by calling the AWS `describe_*` API. The inner `resource_type` class carries metadata (service name, enum operation, id field, name field, arn field, etc.).

```python
@resources.register('ec2')
class EC2(QueryResourceManager):
    class resource_type(TypeInfo):
        service = 'ec2'
        enum_spec = ('describe_instances', 'Reservations[].Instances[]', None)
        id = 'InstanceId'
        ...
```

### Testing Conventions

- Tests use the `test` pytest fixture (defined in `tests/conftest.py`), which provides a `CustodianAWSTesting` instance combining `PyTestUtils` and `PillTest`.
- AWS API calls in unit tests are intercepted by **placebo** (recording/replay). Cassettes live under `tests/data/placebo/<test-name>/`.
- `test.load_policy(data_dict)` is the primary way to instantiate a policy in tests.
- `test.run_policies_strict()` runs the policy and asserts no errors.
- To record new cassettes against real AWS, set `C7N_FUNCTIONAL=yes`.

### Adding a New AWS Resource

1. Create (or extend) a file in `c7n/resources/`, import `from c7n.manager import resources` (or the provider-specific one), and register with `@resources.register('my-resource')`.
2. Define a `resource_type` inner class with `TypeInfo` fields.
3. Add filters and actions using their respective registry decorators.
4. Add tests in `tests/test_<service>.py` with placebo cassettes.

### Monorepo Package Management

`setup.py` files are **auto-generated** from `pyproject.toml` via `tools/dev/poetrypkg.py`. Do not edit `setup.py` directly. To regenerate after updating `pyproject.toml`:

```bash
make pkg-gen-setup
```

All packages share the same version, bumped with `make pkg-increment`.

## File Header Convention

Every Python source file starts with:

```python
# Copyright The Cloud Custodian Authors.
# SPDX-License-Identifier: Apache-2.0
```
