# Accessibility

## Contents

- [Purpose](#purpose)
- [Core principles](#core-principles)
- [Text structure](#text-structure)
- [Plain and easy language](#plain-and-easy-language)
- [Images and alt text](#images-and-alt-text)
- [Links](#links)
- [Tables](#tables)
- [Forms](#forms)
- [Emoji, hashtags, and special characters](#emoji-hashtags-and-special-characters)
- [Media](#media)
- [Documents](#documents)
- [Colour and contrast](#colour-and-contrast)
- [Screen readers and ARIA](#screen-readers-and-aria)
- [Swiss context](#swiss-context)
- [Text types](#text-types)
- [Review checklist](#review-checklist)
- [Sources](#sources)

## Purpose

This reference covers how to make the text itself accessible: structure, alt text, links, tables, forms, media, documents, colour, and screen readers. It does not cover disability terminology, which is in `anti-ableist-language.md`, or plain and easy language in depth, which is in `plain-and-easy-language.md`.

## Core principles

- Accessibility is a precondition for participation, not a favour.
- WCAG 2.2 AA is the baseline. In Switzerland, eCH-0059 V3.0 is the standard for public offerings. It is based on WCAG 2.1 AA, and the federal administration made it binding on 21 May 2021. Check whether eCH-0059 has been updated to WCAG 2.2 AA.
- The four principles are perceivable, operable, understandable, and robust.
- Accessibility is not only technical. It is also language, structure, content, and process.
- Do not claim that a text, page, or document is accessible, barrier-free, or compliant without verification.
- Test with people with disabilities and with assistive technology.
- Accessibility benefits everyone, not only people with disabilities.

## Text structure

- Use one main heading per page or document.
- Use a logical heading hierarchy. Do not skip levels for visual reasons.
- Use real headings, not bold text that looks like a heading.
- Use short paragraphs and one idea per paragraph.
- Use lists for lists, not for layout.
- Use tables for data, not for layout.
- Make the reading order match the visual order.
- Use landmarks on the web: header, navigation, main, footer.
- Give the page or document a meaningful title.
- Set the language of the page or document.
- Avoid long passages in all caps.
- Avoid justified text when it creates uneven spacing.
- Use white space and avoid dense blocks of text.
- Use consistent navigation and consistent labels.

## Plain and easy language

- Use short sentences and common words.
- Prefer the active voice.
- Explain abbreviations and jargon the first time they appear.
- Use examples and summaries.
- Use headings and lists to structure the content.
- Put the most important information first.
- Do not claim Leichte Sprache, Einfache Sprache, FALC, or italiano facile without following the applicable standard and testing with the target group.
- For details, see `plain-and-easy-language.md`.

## Images and alt text

- Every meaningful image needs a text alternative.
- Decorative images need an empty alt attribute or a CSS background.
- Alt text describes the purpose of the image in this context, not the image itself.
- Do not start with "image of" or "picture of" unless the medium matters.
- Do not repeat the caption in the alt text.
- For logos, use the organisation name.
- For icons with visible text, the alt text may be empty if the text already conveys the meaning.
- For icons without visible text, provide an accessible name.
- For charts, describe the type, the data, the trend, and the key takeaway.
- For diagrams, describe the relationships and the flow.
- For maps, describe the location and the route.
- For screenshots, describe what is relevant to the task.
- For images of text, use real text instead.
- For complex images, provide a short alt text and a longer description nearby.
- For emoji used as content, provide the meaning in words.
- Do not use images to convey information that is not available in text.

## Links

- Link text must make sense out of context.
- Avoid "click here", "read more", "here", "link", "mehr", "ici", "qui", and similar.
- Include the destination and, when relevant, the file type and size.
- Example: "Download the annual report (PDF, 2 MB)".
- Say when a link opens in a new tab or window.
- Do not use the same link text for different destinations.
- Use the link text as the accessible name.
- For buttons, use an action verb.
- For navigation, use consistent labels.

## Tables

- Use tables for data, not for layout.
- Include a caption.
- Use header cells and mark their scope.
- Keep the structure simple and avoid merged cells.
- Do not use empty cells for layout.
- For complex tables, provide a summary.
- Make sure the reading order is logical.
- Do not use colour alone to convey meaning.
- On the web, use native table elements.
- In documents, use the table tools of the authoring software.

## Forms

- Every field has a visible label.
- Place the label close to the field.
- Connect the label and the field programmatically.
- Provide instructions before the field.
- Mark required fields in text, not only with an asterisk or colour.
- Provide error messages that say what is wrong and how to fix it.
- Place errors near the field and in a summary.
- Use autocomplete for common fields.
- Group related fields.
- Do not use the placeholder as the only label.
- Do not use CAPTCHA without an accessible alternative.
- Avoid time limits or allow extensions.
- Use native HTML controls.
- Make sure keyboard access works.
- Make sure focus is visible.
- Do not rely on colour alone.
- Use the user's language.
- For Swiss federal forms, follow the applicable language and accessibility guidance.

## Emoji, hashtags, and special characters

- Emoji are read aloud by screen readers with their names. Do not use them as the only carrier of meaning.
- Use emoji sparingly and consistently.
- For hashtags, use CamelCase so screen readers can separate the words. Example: `#InclusiveWriting`.
- For gender markers such as `*`, `:`, or `_`, screen readers may read them or pause. Prefer neutral wording, or explain the marker.
- Do not use ASCII art or decorative special characters.
- Do not replace letters with numbers or symbols.
- Use the correct language attributes for foreign words.
- Use proper quotation marks and dashes.
- Avoid emoji in file names, form labels, and error messages.

## Media

- Provide captions for videos with speech.
- Provide transcripts for audio and video.
- Provide audio description for visual information that is not in the audio.
- Provide sign language interpretation for important videos.
- Do not autoplay media with sound.
- Provide pause and stop controls.
- Avoid flashing content.
- Provide a text alternative for audio-only content.
- Make sure the player is keyboard accessible.
- Provide a summary of the content.
- For Swiss public offerings, check the applicable accessibility standard.

## Documents

- Use real headings, not bold text.
- Use real lists, not manual bullets.
- Use alt text for images.
- Use table headers.
- Set the document language.
- Set the document title.
- Use bookmarks for long documents.
- Use accessible PDF export, with a tagged PDF.
- Check the reading order.
- Avoid scanned PDFs without OCR.
- Provide an accessible HTML version when possible.
- In Word, use the accessibility checker.
- In PowerPoint, use slide titles, alt text, reading order, and captions.
- In Excel, use table headers, named ranges, and alt text.
- In email, use real text, headings, alt text, and descriptive links.

## Colour and contrast

- Text contrast is at least 4.5:1 for normal text and 3:1 for large text.
- Non-text contrast is at least 3:1 for user interface components and graphics.
- Do not use colour alone to convey meaning.
- Use patterns, labels, or text as well.
- Check contrast with a tool.
- Be careful with brand colours.
- Check contrast in light mode and dark mode.
- Check contrast in high contrast mode.

## Screen readers and ARIA

- Use native HTML first.
- Use ARIA only when native HTML cannot do the job.
- Do not use ARIA to fix bad markup.
- Provide accessible names for custom controls.
- Use `aria-label`, `aria-labelledby`, and `aria-describedby` correctly.
- Use `role` only when necessary.
- Announce dynamic content with `aria-live`.
- Make modals trap focus and return focus.
- Change the page title on navigation.
- Test with screen readers such as NVDA, JAWS, VoiceOver, or TalkBack.
- Test with keyboard only.
- Test with zoom and reflow.
- Test with high contrast mode.
- Test with speech input when relevant.

## Swiss context

- eCH-0059 V3.0 is the Swiss accessibility standard for public offerings. It is based on WCAG 2.1 AA, and the federal administration made it binding on 21 May 2021. Check whether eCH-0059 has been updated to WCAG 2.2 AA.
- WCAG 2.2 AA is the baseline.
- The legal framework includes the Behindertengleichstellungsgesetz and the UN Convention on the Rights of Persons with Disabilities. Check the current guidance from the Eidgenössisches Büro für die Gleichstellung von Menschen mit Behinderungen.
- The Federal Chancellery's Sprachweisungen (BBl 2026 278) list the binding language guides for official publications and other federal texts intended for the public.
- The Barrierefreie Verwaltung guide by Agile Schweiz provides practical recommendations for accessible administration.
- The Stadt Bern's Kommunikation und Behinderungen provides language and communication recommendations.
- Do not claim compliance without an audit.

## Text types

### Web

- Use one main heading and a logical hierarchy.
- Provide alt text and captions.
- Use descriptive links.
- Label forms and explain errors.
- Make the page keyboard accessible.
- Set the page language and title.
- Test with zoom and screen readers.

### Email

- Use real text, not images of text.
- Use headings and short paragraphs.
- Provide alt text for meaningful images.
- Use descriptive links.
- Use plain language.
- Provide a text version when possible.

### Social posts

- Use CamelCase hashtags.
- Add alt text and image descriptions.
- Add captions to videos.
- Use emoji sparingly and with words.
- Do not use emoji as the only carrier of meaning.
- Do not use flashing or autoplay media.

### Documents and presentations

- Use real headings, lists, and tables.
- Provide alt text.
- Set the language and title.
- Check the reading order.
- Use accessible PDF export.
- Provide captions and transcripts for embedded media.

### Forms

- Label every field.
- Explain errors.
- Mark required fields in text.
- Use autocomplete.
- Avoid time limits.
- Provide an accessible CAPTCHA alternative.

### News and articles

- Provide alt text and captions.
- Use descriptive links.
- Use plain language.
- Provide transcripts for audio and video.
- Do not use colour alone to convey meaning.

### Job ads

- Provide the application in an accessible format.
- Offer alternative formats and contact persons.
- Do not use inaccessible forms.
- Do not use images of text.
- State the language level and the essential requirements.

## Review checklist

- Is there one main heading and a logical heading hierarchy?
- Are lists and tables used correctly?
- Does every meaningful image have alt text?
- Are decorative images marked as decorative?
- Are links descriptive?
- Are tables captioned and headers marked?
- Are forms labelled and errors explained?
- Are required fields marked in text?
- Are emoji and hashtags accessible?
- Are videos captioned and audio transcribed?
- Are documents tagged and readable?
- Is contrast sufficient?
- Is colour not the only carrier of meaning?
- Is the page keyboard accessible?
- Is the reading order logical?
- Is the language set?
- Is the page title meaningful?
- Is the content in plain language?
- Is the text tested with users?
- Is the compliance claim verified?

## Sources

See `sources.md`, sections Accessibility and Plain and easy language.

Terminology and standards change. Check the current version of these sources before treating any requirement as universal.
