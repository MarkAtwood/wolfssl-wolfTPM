# Contributing to wolfTPM

## Contributor Agreement

External contributors must sign a contributor agreement before pull requests can be merged. When you open your first PR, a wolfSSL team member will ask you to email support@wolfssl.com referencing the PR. The agreement is tracked via wolfSSL's Zendesk ticketing system. Once signed, your PR will be approved for CI testing.

## Fork Workflow

Do not push branches to this repository. Fork to your personal GitHub account and open pull requests from your fork.

## Source Code Rules

CI enforces all of these on every PR. Violations block merge.

### Formatting

- **No trailing whitespace.** Files must end with a newline.
- **No hard tabs** in C, header, or YAML files. Makefiles are exempt.
- **ASCII only.** No non-ASCII bytes in source files. All code, comments, and string literals must be pure ASCII.
- **No CR characters** (`\r`). Use Unix line endings.

### C Style

- **C comments only.** Use `/* */`, not `//`, in all `.c` and `.h` files. The only exceptions are `// NOLINT` and `// cppcheck` suppression comments.
- **No flush-left function calls** (a sign of debug residue).
- **No macros with arguments but empty bodies** in library headers or core source files.

### Security

wolfTPM parses TPM responses from a bus that can be interposed by an attacker. Every length, size, and count field decoded from a TPM response or received packet must be validated against the remaining buffer before it is used for a copy, index, or loop. See `.github/copilot-instructions.md` for the full security review checklist applied to PRs.

### AI Attribution

- **No AI attribution in commits.** CI rejects commits containing `Co-authored-by:` or `Signed-off-by:` trailers that reference:
  - `noreply@anthropic.com`
  - `noreply@openai.com`
  - `+Copilot@users.noreply.github.com`
  - Any `[bot]@users.noreply.github.com` address
- Commits authored by bot email addresses are also rejected.
- **Do not add these trailers.** Your PR will fail CI if they are present.

## PR Requirements

Every PR must include:

- **Description** of the scope of the fix or feature
- **Tracking reference** — `Fixes zd#NNNN` for Zendesk tickets (wolfSSL uses Zendesk, not GitHub Issues, for bug tracking)
- **Test description** — how the change was tested
- **Checklist:**
  - Added or updated tests for the change
  - Updated documentation if applicable
  - Verified `make check` passes

All CI checks must pass before merge.

## Testing Before Submitting

At minimum, run:

```bash
./configure && make check
```

For broader coverage, test the key configurations:

```bash
# Default (auto-selects swtpm + fwtpm on Linux x86_64)
./configure && make check

# Software TPM simulator explicitly
./configure --enable-swtpm && make check

# Firmware TPM (built-in, no external simulator)
./configure --enable-fwtpm && make check

# Linux kernel driver (requires /dev/tpm0)
./configure --enable-devtpm && make check

# Post-quantum (requires wolfSSL built with --enable-mldsa --enable-mlkem --enable-experimental)
./configure --enable-fwtpm --enable-pqc && make check

# Debug build
./configure --enable-debug && make check
```

Use `CFLAGS="-Werror"` to match CI strictness.

## Security Reports

Do not open GitHub issues for security vulnerabilities. Report them to support@wolfssl.com.
