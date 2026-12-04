# Phone-first release gate

Use this gate before publishing a build of the chatbot.

## Must be true

- The first screen can be explored without creating an account.
- The chat composer has a visible label and an accessible description.
- Send, stop, retry, attachment and model controls have text labels or correct accessible names.
- Loading, success and error states are announced through text, not color alone.
- A fresh private chat can be started without exposing another user's history.
- API keys, cookies, local environment files and user exports are not committed.
- The app remains usable at 320px and 360px widths.
- The app remains usable with Android TalkBack and enlarged text.
- The app does not autoplay audio or video.
- Long responses do not trap focus or make the composer unreachable.
- Provider, database, blob and authentication retention behavior is documented.

## Evidence to record

Record the date, device, browser, viewport and result for each check.

| Check | Evidence |
| --- | --- |
| Guest-first entry | URL or screenshot |
| TalkBack navigation | Short screen recording or notes |
| 320px layout | Screenshot |
| Large text | Screenshot |
| API failure | Reproduction steps and result |
| Long response | Reproduction steps and result |
| Secret scan | Command output or CI link |

## Stop conditions

Do not publish if:

- the first interaction requires forced login;
- a user can accidentally see another user's conversation;
- an icon-only control is unlabeled;
- the app reports success while a request failed;
- a provider key is bundled into client code;
- a mobile layout requires horizontal scrolling for core chat actions.
