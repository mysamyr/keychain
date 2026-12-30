# @mysamyr/ui

Ready-to-use React authentication components built on `@mysamyr/react`.

**Requires:** React and React DOM `^19.3.1`.

```sh
npm install @mysamyr/ui @mysamyr/react
```

```tsx
import '@mysamyr/ui/styles.css';
import { AuthProvider } from '@mysamyr/react';
import { AuthNotifications, SignIn } from '@mysamyr/ui';

export function App() {
  return (
    <AuthProvider apiBaseUrl="https://api.example.com">
      <AuthNotifications />
      <SignIn />
    </AuthProvider>
  );
}
```

Import the stylesheet once. It contains only `kc:`-prefixed classes and no global
reset, so it does not affect the rest of your app. In frameworks with server and
client components, render the provider and components from a client component.

## Components

| Component            | Page (`pages` key)                    |
| -------------------- | ------------------------------------- |
| `SignIn`             | `signIn` (`/sign-in`)                 |
| `SignUp`             | `signUp` (`/sign-up`)                 |
| `VerifyEmail`        | `verifyEmail` (`/verify-email`)       |
| `ForgotPassword`     | `forgotPassword` (`/forgot-password`) |
| `ResetPassword`      | `resetPassword` (`/reset-password`)   |
| `ConfirmEmailChange` | `confirmEmailChange`                  |
| `UserProfile`        | `profile` (`/profile`)                |
| `UserButton`         | anywhere                              |
| `AuthNotifications`  | once, anywhere inside the provider    |

Links between components use the provider's `pages`; per-component URL props
override them. Serve `VerifyEmail`, `ResetPassword`, and `ConfirmEmailChange` at
the pages configured in `@mysamyr/express`, because email links point to them;
they read `?token=` from the URL. Components use the provider's `locale` (`en` or
`uk`, falling back to English).

## Custom profile fields

Pass your own fields as children of `UserProfile`. They appear in the Profile tab,
before the email form:

```tsx
import { type SyntheticEvent, useState } from 'react';

import { Button, Input, UserProfile } from '@mysamyr/ui';

function UsernameField() {
  const [username, setUsername] = useState('');

  const handleSubmit = (event: SyntheticEvent<HTMLFormElement>) => {
    event.preventDefault();
    // Save the username with your own API.
  };

  return (
    <form onSubmit={handleSubmit} style={{ display: 'grid', gap: '1rem' }}>
      <Input
        label="Username"
        value={username}
        onChange={event => setUsername(event.target.value)}
      />
      <Button type="submit" size="sm" style={{ justifySelf: 'end' }}>
        Save
      </Button>
    </form>
  );
}

export function ProfilePage() {
  return (
    <UserProfile>
      <UsernameField />
    </UserProfile>
  );
}
```

Each field owns its state, validation, saving, and translations. `UserButton` also
accepts children and shows them in its account dialog, not in the button. `Input`,
`Button`, and `Alert` are exported so that fields match the built-in ones; use them
inside Keychain components, where the scoped style reset applies.

## Theming

Pass `appearance={{ variables, elements }}` to a component, or set CSS variables
in your own CSS, loaded after the stylesheet: `--kc-color-primary`, `--kc-color-primary-hover`,
`--kc-color-primary-light`, `--kc-color-danger`, `--kc-color-danger-hover`,
`--kc-color-danger-light`, `--kc-color-success`, `--kc-color-success-light`,
`--kc-border-radius`, `--kc-input-radius`, `--kc-font-family`, and the gray scale
`--kc-color-gray-50` … `--kc-color-gray-900`.
