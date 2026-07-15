Check out the [Hachimi translation guide](https://hachimi.noccu.art/docs/translation-guide/welcome.html) to understand Hachimi's format and how to install and use the tools to create translations.

## Contribution guidelines
- Commit in logical chunks.
- Follow general standards for messages (short action-descriptor title + extra explanation if needed).
- Do not merge master into your branch unless absolutely necessary.
- Do not create PRs consisting of huge numbers of files or commits if not required.
- Try to avoid batches. Do translations for a topic in one go before submitting a PR.

## Translation guidelines
> [!NOTE]
> I don't have the time to write and format a full guide currently, so here are a few random points to keep in mind.
> Some of these have or will receive automatic implementation through the (legacy) UmaTL tools.

Wish to contribute translations to UmaTL? Please familiarize yourself with these aspects.
Also, it is suggested you join our [Discord server](https://discord.gg/agKWcH8zJq) and ask for the Translator role to aid management, communication, ask questions, and general awareness of the project's state!

Using the [legacy UmaTL tools](https://hachimi.noccu.art/docs/translation-guide/using-umatl) for dialogue/story content is preferred for a number of reasons, including the mentioned formatting and other automation (eg. names), and lending themselves better to long-term management of the tl project.

When working on UI, MDB, tutorials, or other general content, you are **expected to follow** UmaTL's standards.  
Stand-alone dialogue and other "story" content is usually given more flexibility to accommodate the wide range of translators. It is still preferred and requested that you follow UmaTL's standards, however.

⚠️ Please do not translate or copy content already or soon-to-be available in global. This will be imported programmatically or otherwise available at some point.

### General
- UmaTL uses International English (based on American English) to aim for an international audience. Many of the earliest translations were also created in AE.
  - Note: the legacy tools' spell checker uses British English, this is a known "issue".
  - Units are not converted and follow SI representations guidelines. Use a thin space for numeral grouping.
- Numbers should be written out in most cases as per common style guides for media. Exceptions are by-case and usually for explicit values, such as those with units.
- Translations should feel natural and fit the character. Don't be afraid to adjust text as needed to achieve this.
  - The legacy tools include style notes for some characters. Feel free to add your own. Edits of existing ones should be discussed.
- Honorifics are dropped. Let context and speech style indicate.
- Special symbols (♪, ☆, etc) in dialogue are treated as punctuation. Notably, they replace periods and commas in the absence of other punctuation.
- Onomatopoeia are preferred to be "natural" over "descriptors" (i.e. keeping "haah" over "sigh").
  - Also prefer following the audio.
- Elongated words (often with usage of ー or sometimes ～) should elongate vowels wherever fitting.

### Terms
- "Horsegirl" is the standard. This will be enforced for some types of content.
- Skill descriptions use very standardized wording. Reference the latest ones. Full guide later maybe.
- In dialogue, follow terms used by non-dialogue content (eg. UI) where applicable.
- Do not use global terms blindly. Check up with recent material done by me.
  - Consistency is preferred. Terms can be mass-changed at any point if needed.
- Check the [encyclopedia](../Translation-Encyclopedia).

### Formatting
- Line breaks should be visually balanced, with a top-heavy bias if required.
  - Original line breaks are usually ignored.
  - When length difference is short (subjective) between two unbroken lines, the lower one can be longer.
- Where possible, prevent line breaks:
  - Within semantic units, after articles, etc.
  - After ellipsis that don't end the sentence.
  - Orphaning single words with line breaks, including through punctuation.
- En/em dashes use a single space on both sides unless used for interruptions. Thin spaces are also acceptable.
- Double quotes are used: `"`, not `'`. You can also use italics as needed or apply no special formatting if using Title Case. Do not use brackets.
- Quotes and apostrophes use standard/ASCII characters.
- Unicode characters should be used where appropriate for other non-standard characters, especially multi-char groups like ellipsis.
- Ellipsis are followed by a space when used *inside* a sentence. As lead in and out, they do not.
- S-Stuttering at the start of a sentence re-capitalizes the word. Also applies when using ellipsis (Wh… What).
- "Involuntary" sfx and foreign words receive italics.
- Punctuation should be kept inside quotes if part of the quoted content, otherwise outside, regardless of position. When inside, punctuation is not duplicated (quotation marks function as punctuation).
  - The lord said, "Let there be horses!"
  - "Furthermore, the horses will run and also dance." And so were born horsegirls. (In this case, it is preferred to write away commas, but keeping them is acceptable.)
  - However, the kids of this era say "honse".