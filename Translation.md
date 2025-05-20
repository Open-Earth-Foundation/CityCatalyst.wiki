This document covers how we can add and maintain a new language to CityCatalyst.

# Web app

The main codebase uses [i18next](https://www.npmjs.com/package/i18next) for internationalization.

We identify languages by the two-letter [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) code for the language. We do not yet support languages without a 2-letter code or variations on language like `pt-BR` or `fr-CA`.

To add a new language:

- Add a directory `app/i18n/locales/{code}` where `code` is the 2-letter ISO 639 code.
- Add the language code to the `languages` array in `app/i18n/settings.ts`.
- Run `scripts/update-translation.js` with the 2-letter ISO 639 code as the argument. This will create new locale data for the language using the OpenAI API.

The `update-translation.js` file will be run any time new locale data is added, so the translation should stay up-to-date over time automatically.

# Data source catalogue

The data source catalogue includes information about all 3rd-party data sources available for CityCatalyst users. It included translated versions of descriptions of the data sources, including their methodologies, transformations, and so forth.

To add a new language:

- In [CityCatalyst-global-data](https://github.com/Open-Earth-Foundation/CityCatalyst-global-data), run `translate.py` with the two-letter code for the language.

This can be re-run to maintain the language translation.

# Climate actions

Climate actions are used for the climate action prioritization system.

To add a new language:

- In [Climate Action Prioritization](https://github.com/Open-Earth-Foundation/Climate-Action-Prioritization), run the `scripts/translate_actions.py` script with the new language code.

This can be re-run.