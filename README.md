# funya-auth

Authentication and authorization for [Emela](https://emela.dev), as effects. Code that forgets a check does not compile.

- `uses { Identity[User] }`: this function needs a known user
- `uses { Granted[DeleteApp] }`: this function needs permission for that action
- Policies are pure functions
- Works on every target: `js`, `native` and `wasm`

## Install

Not released yet: there is no `v0.1.0` tag, and it needs Emela 0.30, which is not out either. Until then, build Emela from its main branch and use a checkout of this repository through `[replace]`.

```toml
[dependencies]
"github.com/Allianaab2m/funya-auth" = "v0.1.0" # x-release-please-version
```

The root module is `Funya`.

## Usage

```emela
import Funya.{Allow, Authorized, Decision, Deny, Granted, LoggedIn}

type User(name: String)
type App(id: String, owner: String)
type DeleteApp(app: App)

# The policy
fn owner_only(user: User, action: DeleteApp) -> Decision {
  if user.name == action.app.owner { Allow } else { Deny(reason: "not the owner") }
}

# The use case. The app to delete comes from the grant, so it is the one that was checked.
fn delete_app() -> () uses { Granted[DeleteApp], Apps } {
  granted <- Granted[DeleteApp]
  apps <- Apps
  apps.delete(granted.action().app.id)
}

# The edge. Fails with Unauthenticated or Forbidden
fn remove(app: App) {
  with LoggedIn() {
    with Authorized(DeleteApp(app:), owner_only) { delete_app() }
  }
}
```

Without `Authorized`, `Granted[DeleteApp]` is left over, and without `LoggedIn`, `Identity[User]` is. Either is a compile error (E4301) at a function that declares its `uses`, and at the latest at `main`.

[examples/quince](examples/quince) is a whole HTTP API that answers 401 and 403.

## API

### `Funya`

| Effect | Operation | Handlers |
|---|---|---|
| `Identity[U]` | `user() -> U` | `LoggedIn()`, which fails with `Unauthenticated` |
| `Identity[Option[U]]` | `user() -> Option[U]` | `Visitor()`, which lets anonymous callers in |
| `Granted[A]` | `action() -> A` | `Authorized(action, policy)`, which fails with `Forbidden(reason:)` |
| `Credential` | `token() -> Option[Redacted[String]]` | `BearerToken(request)` |
| `Authenticator[U]` | `authenticate(token) -> Option[U]` | `Session.Sessions[U]`, or your own |

A policy is a `fn(U, A) -> Decision`, and a `Decision` is `Allow` or `Deny(reason:)`. It cannot use effects: load what it needs first and put it in the action.

### `Funya.Session`

| Declaration | Description |
|---|---|
| `start(user, ttl) -> Redacted[String]` | Starts a session and returns its token, 256 random bits in hex. Open `SystemRandom` for it |
| `end(token)` | Ends the session |
| `Sessions[U]` | The `Authenticator[U]` that looks sessions up |
| `SessionStore[U]` | `save`, `find` and `delete`. Implement it on your database. It gets the SHA-256 of a token, never the token |
| `MemorySessions[U]` | A store in `State`, for tests |

Expired sessions are refused, but removing their rows is up to the store. Write the type argument of `Sessions[User]` when you open it.

## Testing

`ActingAs(user)` opens `Identity` and `AssumeGranted(action)` opens `Granted`, without a check. Do not use them to serve requests.

```emela
with AssumeGranted(DeleteApp(app:)) { delete_app() }
```

## Limits

- This guards against forgetting, not against hostile code: any module can write a handler of `Granted[DeleteApp]`
- A caller of `Authorized` picks the policy, so it can pick a wrong one of the same type
- There is no password hashing, OAuth, cookie or CSRF support yet

## Development

```sh
emela test                 # js
emela test --target native
emela test --target wasm
```

Run the same in `examples/quince`.

## License

MIT
