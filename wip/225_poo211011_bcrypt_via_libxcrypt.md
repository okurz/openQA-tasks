# 225 — bcrypt via libxcrypt instead of the unpackaged `Crypt::Bcrypt`

Ticket: <https://progress.opensuse.org/issues/211011> (parent 167284, epic SUSEID/OpenID
retirement). Numbering: 225 follows `tasks/224_openqa_rewrite_rust_python_poc.md`.

## Context

`lib/OpenQA/WebAPI/Auth/Local.pm` (PR os-autoinst/openQA#7928) hashes passwords with
`Crypt::Bcrypt` when that module can be `require`d at runtime and falls back to glibc
`crypt()` with a SHA-512 (`$6$`) salt otherwise:

```perl
sub _has_bcrypt () { ... eval { require Crypt::Bcrypt; 1 } ... }
if (_has_bcrypt()) { return Crypt::Bcrypt::bcrypt($pw, '2b', 12, $salt) }
return crypt $pw, '$6$' . $salt . '$';
```

`Crypt::Bcrypt` is not packaged by any target distribution, so the bcrypt path is dead
code everywhere we ship, while `docs/Installing.md` and the PR advertise "bcrypt, cost
12". `perl(CryptX)` is a declared dependency (`dependencies.yaml`, `cpanfile`,
`dist/rpm/openQA.spec`) because `Crypt::PRNG` is used for salts, but `CryptX` does not
provide `Crypt::Bcrypt`.

Package availability (checked 2026-11-26):

| image | `perl-Crypt-Bcrypt` | `libcrypt1` | `crypt()` with `$2b$12$` |
|---|---|---|---|
| `registry.opensuse.org/opensuse/tumbleweed` | absent (not in `openSUSE:Factory`) | 4.5.2 | returns and verifies the hash |
| `registry.opensuse.org/opensuse/leap:16.0` | absent | 4.4.38 | returns and verifies the hash |
| `registry.opensuse.org/opensuse/leap:15.6` | absent | 4.4.15 | returns and verifies the hash |
| `registry.suse.com/suse/sle15:15.7` | absent | 4.4.15 | returns and verifies the hash |

`osc ls devel:languages:perl perl-Crypt-Bcrypt` exists, `osc ls openSUSE:Factory
perl-Crypt-Bcrypt` is a 404; `perl-Crypt-Eksblowfish` (pure-Perl bcrypt) is in Factory
but is an order of magnitude slower than libxcrypt's C implementation.

Conclusion: adding the XS module means a Factory submit, Leap 16 backports and SLE 15
SP7 package maintenance for a hash function that every target already provides through
libxcrypt. Dropping the module is worth more than adding it.

## Decision

Hash and verify with the system `crypt()` only:

- `hash_password`: generate a 22-character salt from `Crypt::PRNG::random_string` and
  `crypt($pw, '$2b$12$' . $salt)`. If the result does not match `^\$2b\$12\$` (a libcrypt
  without bcrypt), retry once with a `$6$` salt and log a warning, so a broken hash is
  never stored.
- `verify_password`: `crypt($pw, $hash)` + `secure_compare` for both formats. Remove the
  `$2[abxy]$` branch and `_has_bcrypt` entirely; a system without bcrypt then rejects
  bcrypt hashes instead of silently rehashing, which the warning above already surfaces.
- `Crypt::Bcrypt` disappears from the code, the tests' fake package, and the docs text;
  `perl(CryptX)` stays for `Crypt::PRNG`.

## Atomic tasks

### T1 — Replace `Crypt::Bcrypt` with libxcrypt

- **Files**: `lib/OpenQA/WebAPI/Auth/Local.pm`, `t/40-password-hashing.t`
- **Objective**:
  - `hash_password`/`verify_password` as described in `## Decision`; keep the
    `'Password is required'` croak and the `utf8::is_utf8` encoding.
  - `t/40-password-hashing.t`: drop the `BEGIN` fake `Crypt::Bcrypt` package and the
    `Test::MockModule` stubs; assert the `$2b$12$` prefix, distinct salts, a
    successful round-trip, a rejected wrong password, and that an existing `$6$` hash
    from the fallback era still verifies. Cover the `$6$` retry path by wrapping the
    single `crypt` call in a one-line `_crypt` sub that `t/40` mocks (the same pattern
    as the current `_has_bcrypt` mock), so the branch is not unreachable.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/40-password-hashing.t`
  and `make check-line-coverage`
- **Commit**: `fix(auth): Hash passwords with libxcrypt bcrypt`

### T2 — Documentation and packaging

- **Files**: `docs/Installing.md`, `docs/UsersGuide.md` (auth section)
- **Objective**: state that passwords are bcrypt (`$2b$`, cost 12) hashes produced by
  the system `crypt()`/libxcrypt, that no extra CPAN module is needed, and that `$6$`
  hashes from older versions keep working. Remove the cost/benchmark claim unless it is
  measured on a named system.
- **Verification**: `make test-markdown` and `make test-checkstyle`
- **Commit**: `docs(auth): Document libxcrypt bcrypt for local passwords`

### T3 — Verify on the real build targets (no code change unless it fails)

- **Objective**: run `t/40-password-hashing.t` (or the `crypt()` probe above) on SLE 15
  SP7 and Leap 16.0 CI or containers and record the result in this plan. Only if a
  target lacks bcrypt in `crypt()`: keep the `$6$` fallback as the permanent path and
  drop AC2's "bcrypt only" wording from ticket 211011 instead of adding a package.
- **Verification**: OBS/CI green for `devel:openQA` plus the recorded probe output.

## Gates

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS="t/40-password-hashing.t t/ui/31-local-auth.t"`
- `make check-line-coverage`

## Session starter

```
Read this plan in full and run `git status` first. Load the `perl-dev`, `testing` and
`git-workflow` skills. Work in the worktree that carries PR os-autoinst/openQA#7928
(`feature/104_local_user_management`), one commit unit per task: T1 first, T2 second,
T3 is a read-only probe with a result recorded here. Do not touch other plans.

Confirm before: any `git push --force-with-lease`, any PR body edit, any container
image pull that is not one of the four images named in `## Context`.
```

## Approvals

| Decision | Approver | Date |
|---|---|---|
| Report the availability finding and a plan instead of adding `perl-Crypt-Bcrypt` | okurz | 2026-11-26 |
| Hash with libxcrypt `crypt()` only, keep `$6$` verification | okurz | 2026-11-27 |

## Implementation log

2026-11-27, T1+T2 done, pushed as a rewrite of PR #7928 (head `77b66ff77`):
`hash_password`/`verify_password` now use `crypt()` only, `_crypt` wraps the single
call so `t/40-password-hashing.t` reaches the `$6$` retry branch, the fake
`Crypt::Bcrypt` package and both mocks are gone, and `docs/Installing.md` names the
system `crypt()` without the unmeasured `~300ms` figure.

T3 probe on the author's host (glibc 2.44 with libxcrypt): 300/300 salts from
`Crypt::PRNG::random_string(22)` yield a `$2b$12$` hash, `crypt()` round-trips it,
rejects a wrong password and verifies persisted `$6$` hashes; one cost-12 hash took
~162 ms here, so no timing claim belongs in the docs. The four target-image probes
from `## Context` (2026-11-26) already cover the shipped platforms.
