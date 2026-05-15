# Language Detection -- Finding the Right Language Automatically

## Why Language Detection Matters

When a user opens the app for the first time, the app needs to show content in the right language. It should:

1. Check if the user has previously selected a language
2. If not, detect the device's system language
3. If the system language is not supported, fall back to English

The language detector runs before any UI renders, ensuring the first screen the user sees is in the correct language.

## Detection Flow

```mermaid
flowchart TD
    Start["App launches"] --> Check{"Saved preference\nin AsyncStorage?"}
    
    Check -->|"Yes"| UseSaved["Use saved language\nSkip detection"]
    Check -->|"No"| Device["Check device locale\nvia expo-localization"]
    
    Device --> Supported{"Locale is\nsupported?"}
    Supported -->|"Yes"| UseDevice["Use device language"]
    Supported -->|"No"| Fallback["Fallback to English\n(en)"]
    
    UseSaved --> Init["Initialize i18next\nwith detected language"]
    UseDevice --> Init
    Fallback --> Init
    
    Init --> Mount["App mounts\nFirst screen in correct language"]
```

## The Detector Implementation

```javascript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import * as Localization from 'expo-localization';
import AsyncStorage from '@react-native-async-storage/async-storage';

// Custom language detector
const languageDetector = {
  type: 'languageDetector',
  async: true,
  detect: async (callback) => {
    try {
      // 1. Check saved preference first (user already chose)
      const saved = await AsyncStorage.getItem('user-language');

      if (saved) {
        callback(saved);
        return;
      }

      // 2. Detect device locale
      const locale = Localization.getLocales()[0]?.languageCode || 'en';

      // 3. Map to supported language or fallback
      const language = SUPPORTED_LANGUAGES.includes(locale) ? locale : 'en';
      callback(language);
    } catch {
      callback('en');
    }
  },
  init: () => {},
  cacheUserLanguage: (language) => {
    // Persist the user's choice
    AsyncStorage.setItem('user-language', language);
  },
};
```

## Supported Languages

```javascript
const SUPPORTED_LANGUAGES = ['en', 'fr', 'sw', 'pt'];

const LANGUAGE_NAMES = {
  en: 'English',
  fr: 'Francais',
  sw: 'Kiswahili',
  pt: 'Portugues',
};
```

**Language support strategy:**

| Language | Locale | Coverage | Priority |
|----------|--------|----------|----------|
| English | en | 100% | Primary (fallback) |
| French | fr | 100% | High (West/Central Africa) |
| Swahili | sw | 80% | Medium (East Africa) |
| Portuguese | pt | 100% | Medium (Angola, Mozambique) |

## Locale Variations

Different regions speak the same language differently:

```javascript
const locales = {
  'en': 'en-US',    // American English (general)
  'en-GH': 'en-GH', // Ghanaian English
  'en-NG': 'en-NG', // Nigerian English
  'fr': 'fr-FR',    // Standard French
  'fr-CD': 'fr-CD', // Congolese French
  'sw': 'sw-TZ',    // Tanzanian Swahili
  'sw-KE': 'sw-KE', // Kenyan Swahili
};
```

The app uses the primary language code (en, fr, sw, pt) for translations but preserves the full locale for date, number, and currency formatting.

## Persisting User Choice

When the user manually changes language, the choice is saved:

```javascript
const changeLanguage = async (languageCode) => {
  await i18n.changeLanguage(languageCode);
  // cacheUserLanguage automatically saves to AsyncStorage
};
```

The saved preference takes priority on the next app launch. This is intentional -- if a French-speaking user prefers English, they should not have to re-select it every time.

## Common Mistakes

1. **Detecting language only at app launch** -- If the user changes system language while the app is running, the app should detect it on the next launch.

2. **Not handling unsupported locales** -- If a user has their phone set to Zulu (zu), the app should gracefully fall back to English, not crash.

3. **Forgetting to persist the choice** -- Without persistence, the user has to select their language every time they open the app.

4. **Not mapping locale variations** -- `fr-CD` (Congolese French) should map to the `fr` translation, not show an error because `fr-CD` is not explicitly defined.

## Where To Go Next

- [Internationalization](./01-internationalization.md) -- Translation framework and usage
- [Testing Strategy](../10-testing/01-testing-strategy.md) -- How to test language switching
