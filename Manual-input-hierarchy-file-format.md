We use a data-driven approach to define the many forms that make up the manual input feature in CityCatalyst. The data is stored in `app/src/lib/util/form-schema/manual-input-hierarchy.json`.

Identifiers in this file are mostly in `kebab-case` (lowercase words connected by dashes). Translations for these words are found in the localisation file at `app/src/i18n/locales/<language>/data.json`.

The manual input hierarchy file is a single JSON object. It has entries for each subsector-scope reference number in the GPC, with keys being the reference number:

```
{
   "I.1.1": { ... },
   "I.1.2": { ... },
   ...
   "II.2.1": { ... },
}
```

Each entry is an object with these properties:

- *methodologies*. An array of possible emissions estimation methodologies. Each methodology is a JSON object with the following properties:
  - *id*. A unique identifier for the methodology. Used to show the title of the methodology on the methodology chooser screen. Adding "-description" to the end gives the translation key used for showing the methodology description.
  - *activityTypeField*. For some reports, we need to show a single field to sort the activities -- often a "fuel type". This identifies the extra field (see below) to use. Note that this only works if there's only one kind of activity in the methodology.
  - *inputRequired*. These are translation keys for the required input needed for this methodology. Note that these are different from the labels of the extra fields, and may be a long clause or a full sentence. These are not used for data validation; only for making a list of required inputs in the methodology chooser.
  - *disabled*. A boolean value. If it's true, the methodology will be shown but not enabled in the methodology chooser.
  - *mostUsed*. A boolean value. If it's true, the methodology will get a little "most used" tablet to indicate that it's a preferred methodology. There should (?) be only one methodology that is "most used" per subsector-scope.
  - *activities*. An array of possible activities to save for this methodology. Most but not all methodologies have only one type of activity. Each activity is an object with the following properties:
    - *
  - *suggestedActivities*.
- *directMeasure*. A single JSON object with the following properties.
  - *id*.
  - *activityTypeField*.
  - *group-by*.
  - *extra-fields*.
  