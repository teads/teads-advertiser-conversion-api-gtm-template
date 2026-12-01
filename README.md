# teads-advertiser-conversion-api-gtm-template
Teads template for Google Tag Manager Server-to-Server for Conversion API

To update this template you can find the appropriate documentation here: https://developers.google.com/tag-manager/templates/gallery#update_your_template

## Click id

The tag takes the click id from the **Click ID Source** variable, then from the URL parameters `dicbo` and `auctid`, then from the `tfpai` cookie.

The Teads pixel stores `tfpai` as base64 of a JSON object, with the Teads click id under the key `teads`. The tag reads that key, through every nested and URL encoded layer, and sends the plain click id. When the cookie holds no Teads click id, the tag sends nothing.

When `tfpai` is in the pixel's format, the tag writes it back in the same format and unencoded, keeping the pixel's other keys. Otherwise it writes the plain click id.

## Consent Settings

This template supports [Google Consent Mode v2](https://developers.google.com/tag-platform/tag-manager/server-side/consent-mode?hl=fr#server-container-server-side). The **Consent Settings** section provides a configurable checkbox:

- **Require ad_storage consent** (default: ON): Reads the `x-ga-gcs` event data field forwarded by the GA4 client and checks `ad_storage` consent before writing the `tfpai` and `tfpsi` cookies.

### Behavior

- **Consent granted**: The tag writes the `tfpai` and `tfpsi` cookies and sends conversion data to the Teads Conversion API.
- **Consent denied**: The tag writes no cookie. It still sends the event, with `privacy.consent_granted: false`, using the click id from the URL or from an existing `tfpai` cookie.
- **Checkbox OFF**: The tag writes the cookies whatever the consent state (backward-compatible behavior).
- **No consent mode configured** (no `x-ga-gcs` in event data): Consent is treated as granted and the cookies are written. To avoid writing them before the user answers the banner, set the Consent Mode default to denied in the CMP or add a blocking trigger.

### Server-side GTM constraints

`isConsentGranted` is a client-side-only GTM API that does not exist in server-side containers. The `access_consent` permission is also unavailable for server containers. The server-side equivalent is parsing the `x-ga-gcs` field forwarded by the GA4 client.

`x-ga-gcs` format: `"G" + version_digit + ad_storage(0/1) + analytics_storage(0/1)` — e.g. `"G100"` means `ad_storage` denied. `ad_storage` is always at index `[2]`. Note: `ad_user_data` is not encoded in `x-ga-gcs`.

### References

- https://developers.google.com/tag-platform/tag-manager/server-side/api?hl=fr
- https://developers.google.com/tag-platform/tag-manager/server-side/consent-mode?hl=fr#server-container-server-side
- https://support.google.com/analytics/answer/9976101?hl=fr#aivsbi1
- https://medium.com/@aristomenis.georgiopoulos/server-side-gtm-consent-mode-v2-the-2026-setup-guide-most-people-get-wrong-ef9d2ae81438
- https://consentcheck.online/how-to-pass-consent-cmp-to-server-side-gtm
