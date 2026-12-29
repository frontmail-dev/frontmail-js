# @frontmail/node

## 0.2.0

### Minor Changes

- ff7f9b0: Initial release of the Frontmail SDKs: isomorphic core client (retries with exponential backoff and
  jitter, automatic idempotency keys, typed errors, Turnstile helpers, `limitRate` / `blockHeadless` /
  `blockList`), the browser SDK (ESM + UMD), React, Vue 3 and Svelte 5 bindings, the Node.js SDK with the
  `frontmail types` CLI, and a drop-in `@emailjs/browser` compatibility package.
- 951c662: Add React Native SDK: `@frontmail/react-native` with `FrontmailProvider`, `useFrontmail`, `useSendEmail`
  (status + `getStatus`), an AsyncStorage-backed `limitRate` storage and `<TurnstileWebView>` for
  Cloudflare Turnstile in a WebView. `sdk-core` no longer relies on `URLSearchParams` / `FormData` being
  present, and `frontmail types` also augments `@frontmail/react-native`.
- 9ff197a: Security hardening.

  - **Breaking:** a private key is refused in web browsers. `createClient` (and therefore
    `@frontmail/browser`, React, Vue and Svelte) throws `private_key_in_browser` when `privateKey` is
    set and the code runs in a browser; `@frontmail/emailjs-compat` rejects `accessToken` there with
    status `400`; `@frontmail/node` warns when imported in a browser and its constructor throws. Pass
    `dangerouslyAllowPrivateKeyInBrowser: true` only for internal tools on trusted machines.
  - `sendForm` / `formToParams` skip password inputs, well-known anti-CSRF fields
    (`csrfmiddlewaretoken`, `_token`, `authenticity_token`, `__RequestVerificationToken`, `_csrf`,
    `csrf_token`) and reserved API names (`accessToken`, `privateKey`, `turnstile_key`, …). New
    `formFields: { include, exclude }` send option.
  - `getStatus` sends the status token in the `X-Frontmail-Status-Token` header instead of `?token=`.
  - `camelize` ignores `__proto__`, `constructor` and `prototype` keys.
  - React Native `<TurnstileWebView>`: `originWhitelist` limited to the widget page and
    `challenges.cloudflare.com`, top-level navigation away from the widget is blocked (links open in
    the system browser), bridge messages are accepted only from the widget page and with the expected
    shape, and `webViewProps` can no longer override `source`, `originWhitelist`, the navigation guard
    or file-access settings.
  - The `@frontmail/browser` UMD size budget is now 3.5 kB gzip.

- 9812003: Template language variants. `SendOptions.locale` (BCP 47, e.g. `'de'`) picks a language of the
  template – the API falls back to the same base language, then to the template's default language.
  `send` sends it as `locale`, `sendForm` as the reserved form field `fm_locale` (a form's own
  `fm_locale` field wins; `formToParams` returns it as `locale`). `SendResult.locale` is the language the
  email was rendered in. `<FrontmailForm>` (React, Vue, Svelte) and `use:frontmailForm` accept a `locale`
  prop. `@frontmail/node`: `locale` on `send` / `sendBatch` items, `locale` on batch results,
  `templates.list()` returns `locales`, and `frontmail types` emits each template's languages as a doc
  comment plus a `<TemplateName>Locale` union type. `sdk-core` also knows the new `translation_*` error
  codes. `@frontmail/emailjs-compat` is unchanged (always the default language).

### Patch Changes

- 4f53524: Turnstile with your own keys on the web, Frontmail's shared key on mobile. `sdk-core` adds the
  `captcha_not_configured` error code (403), the `turnstileKey?: 'org' | 'frontmail'` send option
  (sent as `turnstile_key`) and `getPublicConfig(apiUrl?, fetch?)` (cached `GET /v1/public-config`).
  `<TurnstileWebView>` in `@frontmail/react-native` no longer needs a `siteKey`: by default it uses
  Frontmail's shared mobile widget and `baseUrl`; tokens from your own `siteKey` are sent with
  `turnstileKey: 'org'` automatically. Web forms need your own Turnstile site key (dashboard → Security →
  Bot protection).
- Updated dependencies [ff7f9b0]
- Updated dependencies [951c662]
- Updated dependencies [9ff197a]
- Updated dependencies [6ac2448]
- Updated dependencies [9812003]
- Updated dependencies [4f53524]
  - @frontmail/sdk-core@0.2.0
