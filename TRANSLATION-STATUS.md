# InkCraft translation status — 4.0.0

## Verified source inventory
The Stage 3 source contains 29 language choices and 29 corresponding lesson datasets. Each dataset contains 12 lesson records. The language codes are:

`en`, `tl`, `tgl`, `zh`, `ar`, `ms`, `ja`, `es`, `id`, `hi`, `fr`, `ko`, `pt`, `de`, `zh-TW`, `vi`, `th`, `bn`, `ta`, `it`, `ru`, `nl`, `pl`, `fa`, `ur`, `he`, `sw`, `tr`, `ceb`.

The existing RTL helper sets right-to-left direction for `ar`, `fa`, `ur` and `he`.

## Coverage statement
- **Lesson dataset coverage:** all 29 languages retained; 12 lesson records each.
- **Whole-application interface:** NOT fully translated. Navigation, settings, backup/restore UI, editor labels, coach copy, notifications, onboarding/help and many controls remain English.
- **Fallback:** English remains the source/default interface language. This release deliberately does not claim that English interface strings have been translated into the selected lesson language.
- **Translation quality:** this packaging pass preserved existing datasets; it did not commission or independently certify professional translations.

## Next translation work
Create a reviewed message catalog for every interface string, then translate and native-review each locale. Track per-locale completeness and fall back to English for any missing key. Keep lesson content separate from interface messages.
