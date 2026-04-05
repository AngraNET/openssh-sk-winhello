# OpenSSH SK WinHello (OpenSSH 10.2 Fork)

Use Windows Hello (face, fingerprint, or PIN) to authenticate SSH connections on Windows — no passphrase needed.

This fork patches [tavrez/openssh-sk-winhello](https://github.com/tavrez/openssh-sk-winhello) v2.0.0 to work with **OpenSSH 10.2** (Git for Windows 2.49+). It updates the SK middleware API from v7 to v10 and fixes build issues with current MSYS2 toolchains.

## What this does

OpenSSH supports FIDO/U2F security keys via `ecdsa-sk` and `ed25519-sk` key types. On Windows, accessing FIDO devices normally requires administrator privileges. This DLL bridges OpenSSH to the Windows Hello API, letting you authenticate with:

- **Windows Hello** (face recognition, fingerprint, or PIN via TPM)
- **External FIDO2 security keys** (YubiKey, etc.)
- **Mobile devices** (phone-based authenticators)

## Prerequisites

- **Windows 10 v1903+** or **Windows 11**
- **Windows Hello** configured (Settings > Accounts > Sign-in options)
- **Git for Windows** installed (provides OpenSSH 10.2 at `C:\Program Files\Git\usr\bin\`)

> **Important:** Always use Git Bash (Git for Windows) for SSH operations, not Windows built-in OpenSSH (`C:\Windows\System32\OpenSSH\`). They use different APIs.

## Option 1: Install from pre-built DLL

### 1. Download the DLL

Download `dist/winhello.dll` from this repository and copy it to a permanent location:

```bash
# In Git Bash
mkdir -p /usr/lib
cp winhello.dll /usr/lib/winhello.dll
```

Or place it anywhere on your PATH (e.g. `C:\msys64\mingw64\bin\`).

### 2. Configure SSH

Edit `~/.ssh/config` (create it if it doesn't exist):

```ssh_config
Host *
    SecurityKeyProvider /usr/lib/winhello.dll

Host github.com
    IdentityFile ~/.ssh/id_ecdsa_wh
    IdentitiesOnly yes
```

Adjust the `SecurityKeyProvider` path to wherever you placed the DLL. Use forward slashes or the `C:/...` format.

### 3. Generate a key

In Git Bash:

```bash
ssh-keygen -t ecdsa-sk -O user=YourName -f ~/.ssh/id_ecdsa_wh
```

- When prompted for a passphrase, **press Enter twice** (leave empty) — Windows Hello is your authentication.
- A Windows Hello dialog will appear. Choose your authenticator (face/PIN for built-in, or an external security key).

> **Note:** Use `ecdsa-sk`, not `ed25519-sk`. Most TPMs (including Intel and STM) do not support Ed25519. If you need Ed25519, you'll need an external FIDO2 key that supports it.

### 4. Add the public key to GitHub

```bash
gh ssh-key add ~/.ssh/id_ecdsa_wh.pub -t "Windows Hello ECDSA-SK"
```

Or manually: copy the contents of `~/.ssh/id_ecdsa_wh.pub` and add it at https://github.com/settings/ssh/new.

### 5. Test

```bash
ssh -T git@github.com
```

Windows Hello should prompt you (face/PIN), then GitHub should respond with:

```
Hi YourUsername! You've successfully authenticated, but GitHub does not provide shell access.
```

## Option 2: Build from source

### 1. Install Git for Windows

Download and install from https://gitforwindows.org. This provides OpenSSH 10.2 and Git Bash.

### 2. Install MSYS2

Download and install from https://www.msys2.org. Default location: `C:\msys64`.

After installation, open the **MSYS2 MSYS** terminal (purple icon) and install build dependencies:

```bash
pacman -Syu
pacman -S make gcc openssl-devel autoconf automake libtool pkg-config
```

> **Critical:** Always use the **MSYS** terminal (purple icon), **not** MinGW64 (blue icon). Git for Windows uses the MSYS runtime. A DLL built in MinGW64 will have C runtime mismatches — stderr won't work and enrollment will fail silently.

### 3. Clone and build

In the **MSYS2 MSYS** terminal:

```bash
git clone https://github.com/AngraNET/openssh-sk-winhello.git
cd openssh-sk-winhello
git checkout openssh-10.2-winhello

autoreconf --install
./configure
make
```

The DLL is built at `src/.libs/winhello.dll`.

### 4. Install the DLL

```bash
cp src/.libs/winhello.dll /usr/lib/winhello.dll
```

Or copy it to any location on your PATH:

```bash
cp src/.libs/winhello.dll /c/msys64/mingw64/bin/winhello.dll
```

### 5. Configure and generate key

Follow steps 2-5 from "Install from pre-built DLL" above.

## What was patched (vs upstream v2.0.0)

| Change | File | Why |
|--------|------|-----|
| SK API version v7 -> v10 | `src/sk-api.h` | OpenSSH 10.2 requires middleware API v10 (`0x000a0000`) |
| Added `flags` field to `sk_enroll_response` | `src/sk-api.h` | Required by SK API v10 |
| Added `user_id` fields to `sk_resident_key` | `src/sk-api.h` | Required by SK API v10 |
| Added `SSH_SK_FORCE_OPERATION` and `SSH_SK_ERR_CREDENTIAL_EXISTS` | `src/sk-api.h` | New constants in SK API v10 |
| `strlcpy` -> `strncpy` | `src/winhello.c` | `strlcpy` is not available in MSYS/MinGW toolchains |
| Set `response->flags` from authenticator data | `src/winhello.c` | Required by SK API v10 for enrollment to succeed |

## Troubleshooting

### "Key enrollment failed: invalid format"

- **Wrong build environment:** Rebuild in the MSYS terminal, not MinGW64.
- **Wrong OpenSSH:** Make sure you're using Git for Windows' SSH (`/usr/bin/ssh-keygen` in Git Bash), not Windows built-in SSH.
- **API version mismatch:** Check your OpenSSH version with `ssh -V`. This fork targets OpenSSH 10.2. For older versions, use the [upstream release](https://github.com/tavrez/openssh-sk-winhello/releases).

### Windows Hello dialog doesn't appear (only "security key" or "mobile device")

Your TPM likely doesn't support the requested algorithm. Use `ecdsa-sk` instead of `ed25519-sk`.

### "Permission denied (publickey)" when connecting

- Verify the public key is added to GitHub: `gh ssh-key list`
- Verify `~/.ssh/config` points to the correct key file.
- Run `ssh -vvv -T git@github.com` for detailed debug output.

### No debug output from the DLL

The DLL's stderr may not reach your terminal because `ssh-sk-helper` runs as a separate process. To diagnose DLL issues, rebuild with file-based logging by editing the `skdebug` function in `winhello.c`:

```c
static void skdebug(const char *func, const char *fmt, ...)
{
#if defined(SK_DEBUG)
    va_list ap;
    FILE *logf = fopen("C:\\winhello_debug.log", "a");
    va_start(ap, fmt);
    if (logf) {
        fprintf(logf, "%s: ", func);
        vfprintf(logf, fmt, ap);
        fputc('\n', logf);
        fclose(logf);
    }
    va_end(ap);
#endif
}
```

Then check `C:\winhello_debug.log` after a failed attempt.

## Supported options

| Option | Flag | Notes |
|--------|------|-------|
| User name | `-O user=name` | Recommended. Default is "SSH User" |
| Resident key | `-O resident` | Stores key on authenticator (FIDO2 required) |
| Verify required | `-O verify-required` | Forces PIN on every use |
| No touch required | `-O no-touch-required` | Windows Hello ignores this; touch is always required |

## Credits

- Original project: [tavrez/openssh-sk-winhello](https://github.com/tavrez/openssh-sk-winhello)
- Windows WebAuthn API: [Microsoft webauthn.h](https://github.com/nicktrandafil/webauthn)
- OpenSSH FIDO middleware protocol: [PROTOCOL.u2f](https://github.com/openssh/openssh-portable/blob/master/PROTOCOL.u2f)

## License

LGPL-3.0 (same as upstream). See [LICENSE](./LICENSE).
