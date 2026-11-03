# Accessibility and phone-first checklist

This repository is a Next.js AI chat application. Before publishing a production deployment, verify the following on a low-resource Android device with TalkBack enabled.

## Navigation and focus

- The first interactive control has a visible focus indicator.
- Dialogs and popovers return focus to their trigger when closed.
- Keyboard users can reach model selection, chat history, composer, send, stop, and attachment controls.
- Headings and landmarks are announced in a logical order.

## Chat composer

- The composer has an accessible name and a helpful description.
- Sending, stopping, loading, and error states are announced without relying only on color.
- Enter/Shift+Enter behavior is explained to screen-reader and keyboard users.
- Buttons have text or accessible labels; icon-only buttons are not unlabeled.

## Mobile and low-resource use

- Test at narrow widths such as 320px and 360px.
- Avoid autoplay audio/video and unnecessary animation.
- Keep message history usable with TalkBack swipe navigation.
- Test slow network conditions and a device with limited memory.
- Verify the interface remains usable when text is enlarged.

## Privacy and deployment

- Do not commit `.env`, API keys, cookies, or user exports.
- Explain what data is stored by the selected database, blob, authentication, and model provider.
- Offer a clear way to start a new private chat and sign out when authentication is enabled.
- Review provider retention, logging, and regional data-processing terms before production use.

## Manual release check

1. Run the repository lint command.
2. Run a production build.
3. Run the app on a phone-sized viewport.
4. Test the core chat flow with TalkBack.
5. Test an API failure and a long response.
6. Confirm secrets are supplied through deployment environment variables only.
