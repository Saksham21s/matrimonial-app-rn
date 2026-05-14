# Internationalization -- Speaking Every User's Language

## Why Internationalization Matters

A social discovery app connects people from different regions, cultures, and language backgrounds. In a diverse market like Africa, users speak Swahili, French, Portuguese, Arabic, and dozens of local languages alongside English.

Internationalization (i18n) is not just about translating text. It is about:
- **Cultural adaptation** -- Date formats, number formats, and currency differ by region
- **Right-to-left support** -- Arabic and other RTL languages need mirrored layouts
- **Locale-specific validation** -- Phone number formats, postal codes, and ID numbers vary
- **Accessibility** -- Users should be able to use the app in their preferred language

## Architecture Overview

```mermaid
flowchart TD
    subgraph Framework["i18n Framework\n(i18next + react-i18next)"]
        Init["i18n.init()\n- Resources (translation files)\n- Language detector\n- Namespace config\n- Fallback language"]
        T["useTranslation() hook\nt(key, options)\nReturns localized string"]
        Detector["LanguageDetector\n1. Check saved preference\n2. Check device locale\n3. Fallback to English"]
    end

    subgraph Resources["Translation Resources"]
        EN["en/\nEnglish\nFull translations"]
        FR["fr/\nFrench\nFull translations"]
        SW["sw/\nSwahili\n(Partial)"]
        PT["pt/\nPortuguese\nFull translations"]
    end

    subgraph Namespaces["Namespaces (Folders)"]
        Common["common.json\nShared UI: buttons, labels"]
        Auth["auth.json\nLogin, register, OTP"]
        Matches["matches.json\nFeed, profiles, actions"]
        Chat["chat.json\nMessages, conversations"]
        Subscription["subscription.json\nPlans, payments"]
        Activity["activity.json\nEngagement feed"]
        Preferences["preferences.json\nPartner preferences"]
    end

    subgraph Integration["React Integration"]
        LS["Language switch\nChanges app language\nTriggers re-render"]
        Cache["Cache invalidation\nRefetch localized data\nOn language change"]
        RTL["RTL support\nMirror layouts for\nArabic, Hebrew"]
    end

    Framework --> Resources
    Resources --> Namespaces
    Framework --> Integration
```

## Choosing an i18n Library

| Feature | i18next + react-i18next | react-intl | react-native-i18n |
|---------|------------------------|------------|-------------------|
| Namespace support | Yes (built-in) | No | No |
| Lazy loading | Yes | No | No |
| Pluralization | Built-in | Built-in | Manual |
| Interpolation | {{variable}} syntax | ICU syntax | Template strings |
| RTL support | Plugin available | Built-in | Manual |
| React Native support | Full | Partial | Full |
| Community size | Largest | Large | Small |

**Why i18next is preferred:**
- Namespace organization keeps translation files manageable (not one giant file)
- Lazy loading means users only download their language
- The interpolation syntax is cleaner for React Native
- The plugin ecosystem is mature

## Namespace Organization

Translations are organized by feature, not by screen:

```javascript
const resources = {
  en: {
    common: { /* Shared UI text */ },
    auth: { /* Auth screens */ },
    matches: { /* Matches feed */ },
    chat: { /* Chat screens */ },
    activity: { /* Activity feed */ },
    subscription: { /* Plans, payments */ },
    notifications: { /* Notification text */ },
    accounts: { /* Account settings */ },
    preferences: { /* Partner preferences */ },
    components: { /* UI component text */ },
  },
  fr: { /* Same namespace structure */ },
  sw: { /* Same namespace structure */ },
};
```

**Why namespaces matter:**

| Approach | Problem | Solution |
|----------|---------|----------|
| Single file | 5000+ lines, merge conflicts, hard to review | One file per feature |
| By screen | Duplicate text across screens | By feature (shared context) |
| Flat structure | Key name collisions | Namespace prefix (auth:login.title) |

## Namespace Contents

```javascript
// common.json -- shared UI text
{
  "actions": {
    "continue": "Continue",
    "save": "Save",
    "cancel": "Cancel",
    "confirm": "Confirm",
    "retry": "Retry",
    "close": "Close"
  },
  "errors": {
    "network_error": "Check your internet connection",
    "something_went_wrong": "Something went wrong",
    "session_expired": "Your session has expired"
  },
  "validation": {
    "required": "This field is required",
    "invalid_email": "Enter a valid email address",
    "phone_invalid": "Enter a valid phone number"
  }
}

// auth.json -- auth-specific text
{
  "login": {
    "title": "Welcome Back",
    "subtitle": "Enter your phone to continue",
    "phone_placeholder": "Phone number",
    "send_otp": "Send OTP"
  },
  "otp": {
    "title": "Enter Verification Code",
    "subtitle": "Code sent to {{phone}}",
    "resend": "Resend code",
    "resend_timer": "Resend in {{seconds}}s"
  }
}
```

## Using Translations in Components

```javascript
import { useTranslation } from 'react-i18next';

const LoginScreen = () => {
  const { t, i18n } = useTranslation(['auth', 'common']);

  return (
    <View>
      <Text>{t('auth:login.title')}</Text>
      <Text>{t('auth:otp.subtitle', { phone: maskedPhone })}</Text>
      <Button title={t('common:actions.continue')} />
      <Text>{t('common:errors.network_error')}</Text>
    </View>
  );
};
```

**The namespace prefix pattern:**

| Syntax | Meaning |
|--------|---------|
| `t('auth:login.title')` | Look in auth namespace for login.title |
| `t('common:actions.continue')` | Look in common namespace |
| `t('validation.required', { ns: 'common' })` | Look in common namespace (alt syntax) |
| `t('title')` | Look in default namespace (first one listed) |

## Language Change Detection

When the user changes language, cached data from the API (which may contain localized content) needs to be refreshed:

```javascript
useEffect(() => {
  const handleLanguageChange = () => {
    // Refetch all non-auth data to get localized content
    queryClient.refetchQueries({
      predicate: (query) => {
        const key = query.queryKey[0];
        return key !== 'auth' && !(key === 'user' && query.queryKey[1] === 'profile');
      }
    });
  };

  i18n.on('languageChanged', handleLanguageChange);
  return () => i18n.off('languageChanged', handleLanguageChange);
}, []);
```

**Why not refetch auth queries?** Auth state (tokens, user ID) is not language-dependent. The user profile may have localized content, so it is refetched.

## Pluralization

```javascript
// Translation file
{
  "messages": {
    "unread": "You have {{count}} unread message",
    "unread_plural": "You have {{count}} unread messages"
  }
}

// Component
t('messages:unread', { count: unreadCount })
// count=1: "You have 1 unread message"
// count=5: "You have 5 unread messages"
```

## Interpolation

Variables in translations:

```javascript
// Translation
{
  "greeting": "Hello {{name}}, welcome back!",
  "interest_sent": "Interest sent to {{name}}"
}

// Component
t('greeting', { name: user.first_name })
// "Hello Priya, welcome back!"
```

## Language Switcher UX

```mermaid
flowchart LR
    User["User opens\nLanguage Settings"] --> Options["Show available\nlanguages"]
    Options --> Select["User selects\n'Francais'"]
    Select --> Change["i18n.changeLanguage('fr')\n1. Load fr translations\n2. Update React state\n3. Re-render all components"]
    Change --> Cache["Refetch localized\nAPI data"]
    Cache --> Persist["Save preference\nto AsyncStorage"]
    Persist --> Done["App now shows\nFrench"]
```

## Performance Considerations

| Concern | Solution |
|---------|----------|
| Large translation files | Namespace-based lazy loading (only load what is needed) |
| Re-renders on language change | react-i18next's Trans component is memoized |
| Pluralization rules | i18next handles 100+ language plural rules |
| Date/number formatting | Use Intl API (built into JavaScript engine) |

## Common Mistakes

1. **Hardcoding strings** -- Every user-facing string should go through `t()`. Hardcoded strings cannot be translated.

2. **Forgetting namespace prefix** -- If a key exists in multiple namespaces, the wrong one may be used. Always prefix with the namespace.

3. **Not handling pluralization** -- "1 messages" or "2 message" are common bugs. Use i18next's built-in pluralization.

4. **Ignoring RTL layout** -- Arabic and Hebrew read right-to-left. If the app supports these languages, all layouts must be testable in RTL mode.

## Where To Go Next

- [Language Detection](./02-language-detection.md) -- How the app detects and persists the user's language
- [Testing Strategy](../10-testing/01-testing-strategy.md) -- How to test translations
