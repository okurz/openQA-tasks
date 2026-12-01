# 227 — Unify user account deletion across API and web UI

Ticket: <https://progress.opensuse.org/issues/211011> (parent 167284). Numbering: 227
follows `tasks/226_poo211011_reference_ticket_in_commits.md`.

## Context

After PR os-autoinst/openQA#7928 there are four deletion entry points with three
different implementations:

| entry point | controller | implementation |
|---|---|---|
| `DELETE /api/v1/user/<id>` | `API::V1::User::delete` | find → `anonymize` → `emit_event('openqa_user_deleted')`, no guard |
| `DELETE /api/v1/users/me` | `API::V1::User::delete_self` | same, plus a 400 for `is_deleted` |
| `POST /delete_account` | `Session::delete_account` | guard → `AuditEvents->create(user_delete_account)` → `anonymize` |
| `POST /admin/user/<id>/delete` | `Admin::User::delete` | system guard → `AuditEvents->create(user_delete_account)` → `anonymize` |

Consequences today:

- The system-user guard exists only on the admin web route; both API routes anonymize
  `system` (provider `''`, username `system`), which breaks automatic commenting and
  retrying. The predicate is additionally inlined in
  `templates/webapi/admin/user/index.html.ep:70`.
- Deletion is audited twice under two names: `openqa_user_deleted` (registered in
  `@user_events`, `lib/OpenQA/WebAPI/Plugin/AuditLog.pm:16`) and the unregistered
  `user_delete_account` written directly with `AuditEvents->create`, which bypasses the
  `[audit] blocklist` and `audit_enabled` gating that `emit_event` respects.
- The same direct write is used for `user_register` and `user_password_change`, neither
  registered in the audit plugin, so an operator cannot disable them and they carry no
  `connection_id`.
- Three copies of "find the row, check state, anonymize, record the event" drift apart
  at the next change (the `delete_self` 400 and the admin guard already differ).

The admin table's `deleteUser` JavaScript helper and the unreachable `userid` route
parameter were already removed in PR #7928; do not reintroduce them.

## Decision

One data path, guarded in the model, audited through the plugin:

- `OpenQA::Schema::Result::Users::is_system` holds the predicate; the template, the
  admin controller and the API call it instead of inlining it.
- A new controller helper `delete_user_account` (next to `emit_event` in
  `lib/OpenQA/WebAPI/Plugin/Helpers.pm`) refuses system users, reads the username,
  anonymizes, emits `openqa_user_deleted` and returns the username; every caller renders
  its own response (JSON vs redirect) from that result.
- Register `user_register` and `user_password_change` in `@user_events` and emit them
  with `emit_event`. Extend the helper with an optional explicit actor
  (`emit_event => sub ($c, $event, $data = undef, $actor = undef)`), because a
  registration has no `current_user` and must still record the new account's id.
- `delete_self`'s "already deleted" 400 stays in the API controller (it is a
  response-shape decision, not state).

## Atomic tasks

### T1 — `is_system` row method

- **Files**: `lib/OpenQA/Schema/Result/Users.pm`,
  `templates/webapi/admin/user/index.html.ep`,
  `lib/OpenQA/WebAPI/Controller/Admin/User.pm`, `t/06-users.t`
- **Objective**: add `sub is_system ($self) { !$self->provider && $self->username eq 'system' }`
  next to `is_deleted`; replace the three inlined predicates with `$user->is_system`;
  cover both outcomes (`system` true, a normal user and a `provider => 'Local'` user
  named `system` false) in `t/06-users.t`.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS="t/06-users.t t/ui/31-local-auth.t t/api/15-users.t"`
- **Commit**: `refactor(users): Add Users::is_system predicate`

### T2 — Shared deletion helper

- **Files**: `lib/OpenQA/WebAPI/Plugin/Helpers.pm`, `t/06-users.t`
  (or a new `t/41-audit-log.t` case)
- **Objective**: add
  `delete_user_account => sub ($c, $user) { return undef if $user->is_system; my $username = $user->username; $user->anonymize; $c->emit_event('openqa_user_deleted', {username => $username}); return $username; }`
  and extend `emit_event` with the optional `$actor` argument described in
  `## Decision`.
- **Verification**: helper is exercised through the API and web tests of T3/T4;
  `make test-checkstyle`
- **Commit**: `refactor(users): Add a single account deletion helper`

### T3 — API routes use the helper

- **Files**: `lib/OpenQA/WebAPI/Controller/API/V1/User.pm`, `t/api/15-users.t`
- **Objective**: `delete`/`delete_self` call the helper; render `403` with a clear error
  for the system user, keep `404` for an unknown id and `400` for an already deleted
  self; update the POD of both methods. **Behavior change**: the API can no longer
  anonymize the `system` user.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/api/15-users.t`,
  `make check-line-coverage`
- **Commit**: `fix(api): Refuse deleting the system user through the API`

### T4 — Web routes use the helper

- **Files**: `lib/OpenQA/Shared/Controller/Session.pm`,
  `lib/OpenQA/WebAPI/Controller/Admin/User.pm`, `t/ui/31-local-auth.t`
- **Objective**: both actions call `delete_user_account` and drop their
  `AuditEvents->create`; `Session::delete_account` keeps the provider guard and the
  session invalidation, `Admin::User::delete` keeps the 404. Replace the test
  assertions on `user_delete_account` with `user_deleted` plus an `event_data`
  assertion (the anonymized username must not leak into the audit row).
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS="t/ui/31-local-auth.t t/ui/13-admin.t t/api/15-users.t"`,
  `make check-line-coverage`
- **Commit**: `refactor(auth): Delete accounts through the shared helper`

### T5 — Audit registration and password changes through the plugin

- **Files**: `lib/OpenQA/Shared/Controller/Session.pm`,
  `lib/OpenQA/WebAPI/Plugin/AuditLog.pm`, `t/ui/31-local-auth.t`, `t/41-audit-log.t`
- **Objective**: emit `openqa_user_register` with the new user as actor and
  `openqa_user_password_change` as the logged-in user; add both names to `@user_events`
  so `[audit] blocklist` and `audit_enabled` apply. Assert that a blocklisted event is
  not written (one case in `t/41-audit-log.t`).
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS="t/41-audit-log.t t/ui/31-local-auth.t"`,
  `make check-line-coverage`
- **Commit**: `refactor(audit): Emit user registration and password events`

## Gates

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS="t/06-users.t t/41-audit-log.t t/api/15-users.t t/ui/31-local-auth.t t/ui/13-admin.t"`
- `make check-line-coverage`
- `git log --oneline origin/master..HEAD` shows one change class per commit

## Session starter

```
Read this plan in full and `git status` first; load the `perl-dev`, `testing`, `openqa`
and `git-workflow` skills. Work on PR os-autoinst/openQA#7928's branch after plan 226
(ticket trailers) has been applied, one commit unit per task: T1 → T2 → T3 → T4 → T5.
Each task needs the tests named in its `Verification` line to pass before the commit.

Confirm before: the API behavior change in T3 (the system user can no longer be
deleted through the API), any `git push`, and any PR body edit.
```

## Approvals

| Decision | Approver | Date |
|---|---|---|
| One shared helper instead of the four current paths | pending | |
| API routes refuse the `system` user (breaking for API clients that did this) | pending | |
| Register `user_register`/`user_password_change` in the audit plugin so they become blocklistable | pending | |
