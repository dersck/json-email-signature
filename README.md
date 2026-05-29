# JSON Email Signature

This project has a single source of truth: [signature.html](./signature.html).

The signature is meant to be edited there, opened in a browser, and then copied as rendered content into Gmail. There are no generators or intermediate files in the current setup.

## Workflow

1. Open `signature.html` in your editor and update the data.
2. Open the same file in your browser.
3. Copy the rendered signature, not the HTML source.
4. Go to `Gmail > Settings > See all settings > Signature`.
5. Remove the old signature, paste the new one, and save the changes.
6. Send yourself a test email and review it on both desktop and mobile.

## Important

Gmail does not treat pasted HTML as source code. It only accepts rendered rich content.

That is why the correct workflow is not to paste the markup itself, but to open `signature.html`, preview the signature in the browser, and copy it as it appears on screen.

## If your changes do not show up

In most cases one of these two things is happening:

- the browser is still showing a cached version;
- Gmail still has the previous signature pasted in its editor.

Try this:

1. Close the browser tab where you opened `signature.html`.
2. Open the file again.
3. If it still looks outdated, reload with `Ctrl+F5`.
4. Copy the signature again.
5. In Gmail, delete the previous signature before pasting the new one.

## Design notes

The signature uses tables and inline styles because that tends to hold up better across email clients such as Gmail, Outlook, and Apple Mail.

The content block is intentionally styled like a JSON object, with braces, indentation, and highlighted keys. If you add or remove fields, keep that structure intact so the signature stays readable.

The profile image, name, and role sit at the top so the JSON block can use the full available width underneath. That makes the mobile version more stable without relying on responsive email behavior.

## Photo or avatar

The profile image works best when it comes from a public `https://` URL.

Recommended setup:

- use a square image;
- keep it at `72x72`;
- keep `border-radius: 36px` if you want the circular crop;
- if the image only exists on your local machine, it may display in the browser but not survive when pasted into Gmail.

## Mobile behavior

The layout is intentionally narrow and simple so it can survive small screens and email client quirks more consistently.

The real test is not the Gmail signature editor. The real test is sending yourself an email and opening it on your phone.
