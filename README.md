# Ortis Protocol auth

"Sign in with Ortis": a member signs in with their wallet and the app they sign in to learns, from the chain, whether they are a verified member of the community.

This repository holds the identity provider that makes that work. It is a standard OpenID Connect provider, so any OIDC client library can talk to it. The specs are in [osps](https://github.com/Ortis-Protocol/osps) (OSP-1, still a sketch), the contracts it reads in [contracts](https://github.com/Ortis-Protocol/contracts).

## What is here

| Folder | What it is |
|---|---|
| [`provider`](provider) | The identity provider: OIDC endpoints, the wallet sign-in page, and the claims read from the membership contracts |

A React sign-in component lives in the protocol repository as [`connect-react`](https://github.com/Ortis-Protocol/protocol/tree/main/packages/connect-react).

## How sign-in works

1. Your app sends the member to the provider, as with any OIDC login.
2. The member signs a message with their wallet. No password, no email.
3. The provider checks the signature, reads the member's status from the community's contracts, and returns to your app with an ID token.

## Using it from an app

Each community runs its own provider under its own issuer URL. Point an OIDC client at the issuer's discovery document, `<issuer>/.well-known/openid-configuration`.

| Setting | Value |
|---|---|
| Flow | Authorization code, with PKCE (required) |
| Client authentication | `client_secret_basic` |
| Scopes | `openid`, `email`, `profile`, `netizen` |

The `netizen` scope adds these claims to the ID token:

| Claim | Meaning |
|---|---|
| `netizen:citizen` | The member holds the community's membership NFT |
| `netizen:attester` | The member holds the attester NFT |
| `netizen:tier` | The member's tier |
| `netizen:actor_type` | What kind of actor signed in; always `human` today |
| `groups` | Group names derived from the above, for apps that gate on groups |

Clients are registered by the community that runs the provider, through its configuration. There is no self-service registration.

## Running a provider

See [`provider/README.md`](provider/README.md) for the environment variables, key generation and deployment.

```bash
cd provider
pnpm install --ignore-workspace
pnpm test
pnpm dev
```

## Things to know

- The provider stores its sessions in Supabase and uses thirdweb for part of the wallet sign-in. Both are named in the configuration; neither is replaceable by a setting today.
- The claim names start with `netizen:`, the protocol's earlier name. Deployed apps read those names, so they stay.
- The Fly configuration files in `provider/` are the ones the Röbel and Ortis deployments use. Treat them as examples.
- There is no small client library yet. A standard OIDC library is enough, which is the point of using OIDC.

## Licence

MIT, see [LICENSE](LICENSE).
