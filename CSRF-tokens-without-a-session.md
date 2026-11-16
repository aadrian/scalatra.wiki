# CSRF tokens without a session per request

## Today

`CsrfTokenSupport` keeps the token in the HTTP session and creates it before every request (`prepareCsrfToken()`),
whether the page uses it or not. `isForged` creates a session as well when it reads the token.

- Every request gets a session and a `Set-Cookie`: anonymous visitors, crawlers, API clients, static files. Only
  pages that render the token need the session.
- Sessions cost memory (or storage, if persisted or replicated) until they time out.

Other frameworks don't create a token on every request: they create it only when a page reads it, check only
requests that carry browser credentials, or use no token at all
([1](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html#deferred-csrf-token),
[2](https://www.playframework.com/documentation/3.0.x/ScalaCsrf),
[3](https://pkg.go.dev/net/http#CrossOriginProtection)).

## Proposed change

- The token is created when it is first read (`csrfToken`), not before every request.
- `isForged` never creates a session. An unsafe request that sends a cookie must carry the session's token in the
  parameter or a header, otherwise it gets 403; a session without a token matches nothing. Requests without cookies
  (API clients) are not checked, as today.
- `csrfCredentialHeaders` decides which headers count as browser credentials: `Cookie` by default; apps whose
  browsers send Basic auth add `Authorization`.
- `csrfEagerToken = true` keeps today's behaviour: a token and a session for every request.
- The token is compared in constant time, `resetCsrfToken()` replaces it at sign-in, and the header names can be
  overridden.

Changes for users:

- The session attribute exists only after the first read of `csrfToken`.
- An unsafe request with cookies but without a token in its session (expired session, session created by other
  code) now gets 403.
- `FlashMapSupport` still creates a session per request (separate change).

Because the behaviour changes, this fits 3.3.0 rather than a 3.2.x release.

Possible follow-up: a separate trait without tokens, based on `Sec-Fetch-Site` / `Origin` (like [3]).

## Diagrams

### Today

![Today](images/csrf1-today.png)

### Proposed

![Proposed](images/csrf2-proposed.png)

Green: differs from today.

### Check on each request (proposed)

![Check on each request](images/csrf3-check.png)

"With a cookie" means any header in `csrfCredentialHeaders` (default `Cookie`). If the session or its token is
missing, nothing matches.
