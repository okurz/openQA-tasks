# 223 — Switch away from decommissioned OpenID default

Ticket: poo#211011

## Context

The openSUSE project announced that the public OpenID provider at
`https://www.opensuse.org/openid/` will be decommissioned
([announcement](https://lists.opensuse.org/archives/list/project@lists.opensuse.org/thread/Z5MXIW2EBPTVC3BNOKTULYVX3DXKBQLK/)):

> "The public OpenID provider at https://www.opensuse.org/openid/ will be decommissioned.
> No replacement will be provided. It will no longer be possible for third-party services
> to utilize openSUSE accounts."

openQA currently defaults to `auth.method = OpenID` (`lib/OpenQA/Setup.pm:166`) and
`openid.provider = 'https://www.opensuse.org/openid/user/'` (`lib/OpenQA/Setup.pm:196`).
The underlying implementation uses `Net::OpenID::Consumer`, which implements OpenID 1.1/2.0
(an obsolete protocol; not OpenID Connect/OIDC).

Once `https://www.opensuse.org/openid/` is shut down, any openQA installation relying on
default settings will fail on login. Users will encounter HTTP errors or timeouts when
claiming OpenID identities, preventing login and initial administrator account creation.

## Impact Analysis

1. **New and default openQA installations**:
   - Out-of-the-box setups (RPM packages, containerized setups, developer checkouts) that do
     not explicitly configure `[auth] method` in `openqa.ini` will be broken.
2. **Existing public instances (specifically `openqa.opensuse.org` / o3)**:
   - o3 currently uses OpenID. Existing database user rows have identities of the form
     `username = 'https://www.opensuse.org/openid/user/<nick>'` and `provider = ''`.
   - All permissions (`is_admin`, `is_operator`), API keys, comments, and audit logs are
     tied to these user records.
   - Migrating o3 to a new auth method (such as an internal openSUSE OIDC/OAuth2 provider or
     Local accounts) without an account migration script would orphan user permissions, API keys,
     and history, or trigger an auth provider mismatch exception in
     `OpenQA::Schema::ResultSet::Users::create_user`.
3. **Third-party / Downstream instances**:
   - As stated in the openSUSE announcement, third-party services will not be able to utilize
     openSUSE accounts. Any downstream deployment relying on `opensuse.org/openid` must switch
     to an alternative provider.
4. **Dependencies and Packaging**:
   - `perl(Net::OpenID::Consumer)` in `dist/rpm/openQA.spec`, `cpanfile`, and `dependencies.yaml`
     is a dependency for OpenID 2.0. Deprecating and ultimately removing OpenID will eliminate
     this legacy CPAN dependency.

## Decision: Choice of New Default Auth Method

Evaluating alternatives for openQA's default authentication method:

- **`None`**: Automatically logs in as a single hardcoded administrator. Insecure for public
  or shared deployments; suitable only for single-user dev environments.
- **`Fake`**: Development only, hardcoded mock users. Insecure for production.
- **`OAuth2`**: Standard modern protocol, but cannot work out-of-the-box without credentials
  (`key`, `secret`, `authorize_url`, `token_url`). If openQA defaulted to `OAuth2` with no
  configuration, it would fail to boot (`croak 'No OAuth2 provider selected'`).
- **`Local`** (Built-in username & password authentication):
  - Self-contained: requires zero external services, secrets, or internet connectivity.
  - Secure: first registered user becomes administrator; subsequent registrations are standard
    users.
  - Designed in `tasks/203_local_user_management.md` and already implemented on
    `feature/local_auth`.
  - Best-practice default for self-hosted server software.

**Decision**:

1. Deprecate `OpenID` immediately with a startup warning.
2. Land `Local` authentication (`feature/local_auth`) and make `Local` the default `auth.method`.
3. Provide an administrator migration script to convert existing OpenID user records in the
   database to a new provider (`Local` or `OAuth2`) without losing user roles, API keys, or
   audit history.
4. Update documentation, container configs, and helm charts to use `Local`.
5. Remove `OpenID` and `Net::OpenID::Consumer` in a subsequent cleanup release once the grace
   period expires.

## Implementation Setup: Dedicated Git Worktree

Implementation will be performed in a separate git worktree to avoid disrupting the main
checkout:

```sh
# Create worktree and feature branch based on feature/next
git worktree add ../openQA-worktree-openid-migration -b feature/223_switch_away_from_decommissioned_openid feature/next
cd ../openQA-worktree-openid-migration
```

When work is completed and merged:

```sh
git worktree remove ../openQA-worktree-openid-migration
```

## Gates

Before declaring any commit done, the following checks must pass:

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS=<touched_test>`
- `make check-line-coverage`

Commit messages must follow the 50/80 Conventional Commits format with hard-wrapped body text.

## Atomic Tasks

### T1 — Deprecate OpenID with Startup Warning and Documentation

- **Files**:
  - `lib/OpenQA/Setup.pm`
  - `docs/Installing.md`
  - `t/03-auth.t`
- **Objective**:
  - If `auth.method eq 'OpenID'`, log a warning at startup:
    `OpenID 2.0 authentication is deprecated. The public provider https://www.opensuse.org/openid/ is being decommissioned. Migrate to 'Local' or 'OAuth2'.`
  - Update `docs/Installing.md` noting the upcoming decommissioning of the openSUSE OpenID
    provider and migration requirement.
  - Test: Assert warning is logged when starting with `OpenID` in `t/03-auth.t`.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/03-auth.t`
- **Commit**: `feat(auth): Warn on deprecated OpenID authentication method`

### T2 — Merge and Integrate Local Auth Provider

- **Files**:
  - `lib/OpenQA/Schema/Result/Users.pm`
  - `lib/OpenQA/WebAPI/Auth/Local.pm`
  - `lib/OpenQA/Shared/Controller/Session.pm`
  - `lib/OpenQA/WebAPI/Controller/Admin/User.pm`
  - `templates/webapi/main/login.html.ep`
  - `templates/webapi/session/register.html.ep`
  - `t/06-users.t`
  - `t/40-password-hashing.t`
  - `t/ui/31-local-auth.t`
- **Objective**:
  - Merge the verified `feature/local_auth` commits (from Task 203) introducing `Local` auth
    provider, bcrypt password hashing via `CryptX`, registration, password change, and local
    user administration.
- **Verification**:
  - `COVERAGE=1 make test-unit-and-integration TESTS=t/ui/31-local-auth.t`
  - `make check-line-coverage`
- **Commit**: `feat(auth): Integrate Local auth provider`

### T3 — Switch Default Auth Method from OpenID to Local

- **Files**:
  - `lib/OpenQA/Setup.pm`
  - `etc/openqa/openqa.ini`
  - `container/openqa_data/data.template/conf/openqa.ini`
  - `container/webui/conf/openqa.ini`
  - `container/helm/openqa/templates/configmap.yaml`
  - `t/config.t`
  - `t/ui/05-auth.t`
- **Objective**:
  - Change default `auth.method` from `'OpenID'` to `'Local'` in `Setup.pm`.
  - Update `etc/openqa/openqa.ini` comments to show `Local` as default.
  - Update container configs and Helm configmap templates to `method = Local`.
  - Adapt existing tests that assume `OpenID` default (`t/config.t`, `t/ui/05-auth.t`).
- **Verification**:
  - `COVERAGE=1 make test-unit-and-integration TESTS="t/config.t t/ui/05-auth.t"`
  - `make check-line-coverage`
- **Commit**: `feat(auth): Switch default authentication method from OpenID to Local`

### T4 — Add Migration Script for Existing OpenID User Accounts

- **Files**:
  - `script/openqa-migrate-auth-provider`
  - `t/45-scripts-openqa-migrate-auth-provider.t`
  - `docs/Installing.md`
- **Objective**:
  - Create `script/openqa-migrate-auth-provider` with `Getopt::Long::Descriptive`:
    - `--from-provider <provider>` (default `''` for OpenID).
    - `--to-provider <provider>` (e.g. `'Local'` or `'oauth2@opensuse'`).
    - `--strip-prefix <regex>` (e.g. `'^https://www.opensuse.org/openid/user/'`) to transform
      OpenID URLs into plain usernames.
    - `--dry-run`: Output planned changes without applying to database.
    - `--apply`: Perform database migration in a single transaction.
  - Verify and handle collisions: if a target username already exists, fail with actionable
    error details.
  - Maintain all existing foreign key relationships (API keys, comments, audit events,
    developer sessions).
  - Document the migration procedure in `docs/Installing.md`.
- **Verification**:
  - `COVERAGE=1 make test-unit-and-integration TESTS=t/45-scripts-openqa-migrate-auth-provider.t`
  - `make check-line-coverage`
- **Commit**: `feat(admin): Add script to migrate user accounts across auth providers`

### T5 — Documentation and Container Cleanup

- **Files**:
  - `docs/Installing.md`
  - `docs/GettingStarted.md`
  - `docs/ContainerizedSetup.md`
  - `docs/Contributing.md`
  - `container/openqa_data/scripts/set_openid` (deprecate or replace with local admin helper)
- **Objective**:
  - Update all documentation files describing `Local` as the default auth method.
  - Document initial administrator setup via registration or CLI helper.
  - Update containerized setup guides to reflect `Local` user creation instead of `set_openid`.
- **Verification**:
  - `make test-markdown`
  - `make test-checkstyle`
- **Commit**: `docs(auth): Document Local auth default and migration away from OpenID`

## Session starter

```sh
# Ensure working tree clean
git status

# Create and switch to separate worktree for this feature
git worktree add ../openQA-worktree-openid-migration -b feature/223_switch_away_from_decommissioned_openid feature/next
cd ../openQA-worktree-openid-migration

# Run base checks
make tidy
make test-checkstyle
```

## Approvals

- Decision: Deprecate OpenID, adopt Local auth as the out-of-the-box default, provide user migration tool for o3/existing deployments.
- Approver: okurz
- Date: 2026-11-26

## Status & Commits

Work completed across two decoupled pull requests:

### 1. Targeted Warning PR (Standalone on `origin/master`)

- **PR**: https://github.com/os-autoinst/openQA/pull/8173
- **Branch**: `feature/warn_decommissioned_openid_provider`
- **Commit**: `8563873ba` feat(auth): Warn on decommissioned openSUSE OpenID
- **Summary**: Checks `provider` in `auth_setup` in `OpenQA::WebAPI::Auth::OpenID` and warns on server startup if configured to point to `opensuse.org/openid` (including the default configuration), without alerting on custom private OpenID servers. Documents decommissioning in `docs/Installing.md`.

### 2. Stacked PR (Based on PR #7928)

- **PR**: https://github.com/os-autoinst/openQA/pull/8174 (Draft)
- **Branch**: `feature/104_local_user_management_2` (stacked on `okurz/feature/104_local_user_management`)
- **Commits**:
  - `318255f06` feat(auth): Warn on decommissioned openSUSE OpenID
  - `8becda7f8` feat(auth): Default to Local authentication method
  - `174d9b9e9` feat(admin): Add script to migrate user auth providers
  - `6c94dddf0` docs(auth): Update documentation for Local auth default
- **Summary**: Switches openQA default authentication to `Local` in `Setup.pm`, `openqa.ini`, and container configurations; adds `script/openqa-migrate-auth-provider` with dry-run and collision detection for migrating existing user records; updates documentation.
