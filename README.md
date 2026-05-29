# JSON Email Signature

A compact HTML email signature designed to look like a formatted JSON object.

Instead of using a traditional contact-card layout, this template presents profile data as a small code-like block, with highlighted keys, nested structure, and a visual hierarchy that still works in constrained email clients.

## Preview

![JSON email signature preview](assets/preview-json-email-signature.png)

## What This Project Is

This repository contains a single HTML signature template with a JSON-inspired presentation.

It is meant to be:

- edited directly as a standalone file;
- previewed in the browser;
- copied as rendered rich content into an email signature editor.

The goal is not to generate signatures from code at runtime. The goal is to keep one simple, portable source file that can be customized quickly and reused across email clients that accept formatted signatures.

## Design Direction

The signature is built around three ideas:

- a profile header with avatar, name, and role;
- a JSON-like contact block with indentation and nested fields;
- a restrained palette that remains legible in both light and dark environments.

The current layout places the avatar at the top so the JSON block can use the full width below it. That tradeoff improves readability on mobile and avoids the common issue where narrow email clients push fields into awkward line breaks.

## Why The Markup Looks Old-School

Email signatures still benefit from conservative HTML.

This template uses:

- tables for layout;
- inline styles for presentation;
- simple spacing and typography rules;
- public image URLs for the avatar.

That is intentional. A signature can look clean while still being built with the kind of markup that survives Gmail, Outlook, Apple Mail, and similar clients more reliably.

## Customization

All edits happen in [signature.html](./signature.html).

The parts you will usually change are:

- avatar image URL;
- name and role;
- contact values inside the JSON block;
- color palette;
- spacing and font sizes.

If you add or remove fields, keep the JSON rhythm intact. The design depends on indentation, braces, commas, and key/value contrast to read well at a glance.

## Usage

1. Open `signature.html` in your editor.
2. Update the avatar, personal data, and links.
3. Open the same file in a browser.
4. Copy the rendered signature, not the HTML source.
5. Paste it into the signature editor of your email client.
6. Send yourself a test email and review the result on desktop and mobile.

## Notes

- Rich signature editors usually expect rendered content, not raw HTML pasted as source.
- If the avatar should persist correctly after pasting, use a public `https://` image URL.
- If your changes do not show up immediately, reload the local HTML file and replace the previous signature instead of pasting over it.
- Some email clients may shift colors slightly in dark mode, so contrast matters more than exact brand color fidelity.

## Project Structure

```txt
assets/
  preview-json-email-signature.png
README.md
signature.html
```
