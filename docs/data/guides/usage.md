---
title: Usage
description: How to use @zairakai/js-i18n, in a bundler or in the browser, with examples of translation, pluralization, locales and errors.
---

## In the browser

The library is made for the web: ESM and CommonJS builds, no Node.js built-ins, `"sideEffects": false`. A bundler keeps only what you import (the tests of this repository check it with esbuild): a project that imports `applyPluralization` alone gets a few hundred bytes. `createTranslator` validates the translations with `zod`, so it brings `zod` with it.

There is no minimum browser version.

## Basic translation

```typescript
import { createI18n } from '@zairakai/js-i18n'

const i18n = createI18n(
  {
    en: {
      welcome: 'Welcome, :name!',
      auth: {
        login: 'Sign in',
        logout: 'Sign out',
      },
    },
    fr: {
      welcome: 'Bienvenue, :name !',
      auth: {
        login: 'Se connecter',
        logout: 'Se déconnecter',
      },
    },
  },
  'en'
)

i18n.__('welcome', { name: 'Stan' }) // "Welcome, Stan!"
i18n.__('auth.login')               // "Sign in"
```

## Pluralization: singular, plural and ranges

```typescript
import { createI18n } from '@zairakai/js-i18n'

const i18n = createI18n({
  en: {
    apples: '{0} No apples|{1} One apple|[2,*] :count apples',
    files: '[0,1] :count file|[2,*] :count files',
  },
})

i18n.__('apples', 0) // "No apples"
i18n.__('apples', 1) // "One apple"
i18n.__('apples', 5) // "5 apples"
```

## Count and replacements together

```typescript
i18n.__('files', 3, { extra: 'info' }) // "3 files"
```

## Managing locales at runtime

```typescript
i18n.setLocale('fr')
i18n.getLocale()              // "fr"
i18n.getAvailableLocales()    // ["en", "fr"]

i18n.setTranslations('de', { welcome: 'Willkommen, :name!' })
i18n.addTranslations('de', { auth: { login: 'Anmelden' } })

i18n.hasTranslation('auth.login', 'de') // true
i18n.hasTranslation('auth.logout', 'de') // false
```

## Error handling: what throws and when

Translation data is validated at runtime. Invalid structures (e.g. loading from an API or external JSON) throw an `Error` with a descriptive message indicating exactly what is wrong.

```typescript
import { createI18n } from '@zairakai/js-i18n'

try {
  const data = await fetchTranslations() // unknown external data
  const i18n = createI18n(data, 'en')
} catch (e) {
  // e.message describes the invalid field and its path
  console.error('Invalid translation data:', (e as Error).message)
}
```

The same applies to `setTranslations()`, `addTranslations()`, and `translate()` when replacements are malformed.

## Pluralization syntax: the forms a translation can take

The pluralization format follows Laravel's `trans_choice` pattern exactly.

| Pattern | Matches | Example |
| :--- | :--- | :--- |
| `{0}` | Exactly 0 | `{0} No items` |
| `{1}` | Exactly 1 | `{1} One item` |
| `{n}` | Exactly n | `{5} Exactly five` |
| `[2,*]` | 2 and above | `[2,*] :count items` |
| `[0,1]` | 0 or 1 | `[0,1] :count file` |
| `[1,10]` | Between 1 and 10 (inclusive) | `[1,10] a few items` |

Forms are separated by `|`. The `:count` placeholder is automatically replaced by the count value.

```typescript
// Full example
'{0} No apples|{1} One apple|[2,*] :count apples'
```

</details>
