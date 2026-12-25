---
name: two-factor-authentication-best-practices
description: Set up TOTP authenticator apps, email/SMS OTP codes, backup codes, trusted devices, and 2FA sign-in flows with Better Auth's twoFactor plugin. Use for MFA, multi-factor authentication, authenticator setup, or login security in Better Auth.
metadata:
  opencode/autoinvoke: true
---

## Setup

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

1. Add the `twoFactor()` plugin, with an `issuer`, to the server config
2. Add `twoFactorClient()` to the client config
3. Run `npx auth@latest migrate` (built-in adapter), or generate and push for Drizzle/Prisma
4. Confirm the user table now has a `twoFactorSecret` column

```ts
import { betterAuth } from "better-auth";
import { twoFactor } from "better-auth/plugins";

export const auth = betterAuth({
  appName: "My App",
  plugins: [
    twoFactor({
      issuer: "My App",
    }),
  ],
});
```

### Client setup

```ts
import { createAuthClient } from "better-auth/client";
import { twoFactorClient } from "better-auth/client/plugins";

export const authClient = createAuthClient({
  plugins: [
    twoFactorClient({
      onTwoFactorRedirect() {
        window.location.href = "/2fa";
      },
    }),
  ],
});
```

## Turning 2FA on for a user

Password verification is required. The call returns a TOTP URI (for the QR code) and backup codes.

```ts
const enable2FA = async (password: string) => {
  const { data, error } = await authClient.twoFactor.enable({
    password,
  });

  if (data) {
    // data.totpURI — generate a QR code from this
    // data.backupCodes — display to user
  }
};
```

`twoFactorEnabled` only becomes `true` after the first successful TOTP verification. `skipVerificationOnEnable: true` overrides that, but is not recommended.

## TOTP (authenticator apps)

### Showing the QR code

```tsx
import QRCode from "react-qr-code";

const TotpSetup = ({ totpURI }: { totpURI: string }) => {
  return <QRCode value={totpURI} />;
};
```

### Verifying a code

Codes from one period either side of the current time are accepted:

```ts
const verifyTotp = async (code: string) => {
  const { data, error } = await authClient.twoFactor.verifyTotp({
    code,
    trustDevice: true,
  });
};
```

### TOTP options

```ts
twoFactor({
  totpOptions: {
    digits: 6, // 6 or 8 digits (default: 6)
    period: 30, // Code validity period in seconds (default: 30)
  },
});
```

## OTP over email/SMS

### Configuring delivery

```ts
import { betterAuth } from "better-auth";
import { twoFactor } from "better-auth/plugins";
import { sendEmail } from "./email";

export const auth = betterAuth({
  plugins: [
    twoFactor({
      otpOptions: {
        sendOTP: async ({ user, otp }, ctx) => {
          await sendEmail({
            to: user.email,
            subject: "Your verification code",
            text: `Your code is: ${otp}`,
          });
        },
        period: 5, // Code validity in minutes (default: 3)
        digits: 6, // Number of digits (default: 6)
        allowedAttempts: 5, // Max verification attempts (default: 5)
      },
    }),
  ],
});
```

### Sending and verifying

Send with `authClient.twoFactor.sendOtp()`; verify with `authClient.twoFactor.verifyOtp({ code, trustDevice: true })`.

### How OTP codes are stored

```ts
twoFactor({
  otpOptions: {
    storeOTP: "encrypted", // Options: "plain", "encrypted", "hashed"
  },
});
```

Custom encryption is supported too:

```ts
twoFactor({
  otpOptions: {
    storeOTP: {
      encrypt: async (token) => myEncrypt(token),
      decrypt: async (token) => myDecrypt(token),
    },
  },
});
```

## Backup codes

These are generated automatically when 2FA is enabled, and each works exactly once.

### Displaying them

```tsx
const BackupCodes = ({ codes }: { codes: string[] }) => {
  return (
    <div>
      <p>Save these codes in a secure location:</p>
      <ul>
        {codes.map((code, i) => (
          <li key={i}>{code}</li>
        ))}
      </ul>
    </div>
  );
};
```

### Regenerating

Regeneration invalidates every previous code:

```ts
const regenerateBackupCodes = async (password: string) => {
  const { data, error } = await authClient.twoFactor.generateBackupCodes({
    password,
  });
  // data.backupCodes contains the new codes
};
```

### Recovering with a backup code

```ts
const verifyBackupCode = async (code: string) => {
  const { data, error } = await authClient.twoFactor.verifyBackupCode({
    code,
    trustDevice: true,
  });
};
```

### Backup code options

```ts
twoFactor({
  backupCodeOptions: {
    amount: 10, // Number of codes to generate (default: 10)
    length: 10, // Length of each code (default: 10)
    storeBackupCodes: "encrypted", // Options: "plain", "encrypted"
  },
});
```

## 2FA during sign-in

When 2FA is required, the response carries `twoFactorRedirect: true`.

### The flow

1. Call `signIn.email({ email, password })`
2. In `onSuccess`, check `context.data.twoFactorRedirect`
3. If `true`, send the user to the `/2fa` verification page
4. Verify via TOTP, OTP, or backup code
5. Successful verification creates the session cookie

```ts
const signIn = async (email: string, password: string) => {
  const { data, error } = await authClient.signIn.email(
    { email, password },
    {
      onSuccess(context) {
        if (context.data.twoFactorRedirect) {
          window.location.href = "/2fa";
        }
      },
    }
  );
};
```

Server-side, with `auth.api.signInEmail`, check `"twoFactorRedirect" in response`.

## Trusted devices

Pass `trustDevice: true` while verifying. Trust lasts 30 days by default (`trustDeviceMaxAge`) and refreshes on each sign-in.

## Security considerations

### Sessions

The sequence runs: credentials → session removed → temporary 2FA cookie (10 minutes by default) → verify → session created.

```ts
twoFactor({
  twoFactorCookieMaxAge: 600, // 10 minutes in seconds (default)
});
```

### Rate limiting

Built in: 3 requests per 10 seconds across all 2FA endpoints. OTP adds its own attempt limit:

```ts
twoFactor({
  otpOptions: {
    allowedAttempts: 5, // Max attempts per OTP code (default: 5)
  },
});
```

### Encryption at rest

TOTP secrets are encrypted with the auth secret; backup codes are encrypted by default; OTP storage is configurable (`"plain"`, `"encrypted"`, `"hashed"`). Verification uses constant-time comparison.

Note that 2FA can only be enabled on credential (email/password) accounts.

## Turning 2FA off

Password confirmation is required, and trusted-device records are revoked:

```ts
const disable2FA = async (password: string) => {
  const { data, error } = await authClient.twoFactor.disable({
    password,
  });
};
```

## A complete configuration

```ts
import { betterAuth } from "better-auth";
import { twoFactor } from "better-auth/plugins";
import { sendEmail } from "./email";

export const auth = betterAuth({
  appName: "My App",
  plugins: [
    twoFactor({
      // TOTP settings
      issuer: "My App",
      totpOptions: {
        digits: 6,
        period: 30,
      },
      // OTP settings
      otpOptions: {
        sendOTP: async ({ user, otp }) => {
          await sendEmail({
            to: user.email,
            subject: "Your verification code",
            text: `Your code is: ${otp}`,
          });
        },
        period: 5,
        allowedAttempts: 5,
        storeOTP: "encrypted",
      },
      // Backup code settings
      backupCodeOptions: {
        amount: 10,
        length: 10,
        storeBackupCodes: "encrypted",
      },
      // Session settings
      twoFactorCookieMaxAge: 600, // 10 minutes
      trustDeviceMaxAge: 30 * 24 * 60 * 60, // 30 days
    }),
  ],
});
```
