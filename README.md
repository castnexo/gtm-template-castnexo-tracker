# Castnexo Tracker: Google Tag Manager tag

A Custom Template tag for **Google Tag Manager (Web)** that installs the
**Castnexo Tracker** script on your site, so you don't have to paste code into
the HTML by hand.

## What it does

Castnexo Tracker is an analytics and attribution platform. It captures traffic
source, user behavior and conversions with attribution. This template injects
the tracker script and lets you configure the workspace from the GTM
interface.

## Requirements

A Castnexo account with an active workspace. You can find the **Workspace ID**
on the Installation page of your dashboard
([castnexo.com.br](https://castnexo.com.br)). Without a Castnexo account, the
script does not collect any data.

## Configuration

| Field | Required | Description |
|-------|----------|-------------|
| Workspace ID | Yes | The UUID of your Castnexo workspace |
| Disable checkout link decoration | No | Decoration (Hotmart, Kiwify and similar platforms) is on by default. Check this box to turn it off |
| Checkout link cookie | No | Used when decoration is off |
| Source parameter in the checkout URL | No | Used when decoration is off (default: `src`) |
| Cross-domain linking domains | No | Every domain in a cross-domain flow (the same visitor across different domains). List all of them, including the current one. The tracker must be installed on every listed domain |
| Session timeout | No | In milliseconds (default: 1800000) |
| UTM lifetime | No | In days (default: 7) |
| DataLayer name | No | Only for platforms that push events to a dataLayer with a non-standard name. Separate multiple names with commas (default: `window.dataLayer`) |
| Disable e-commerce capture | No | E-commerce capture (`begin_checkout` and `purchase` from the dataLayer) is on by default. Check this box to turn it off |
| Disable the deeplink engine | No | The deeplink engine (`?lnk=` URL parameter) is on by default. Check this box to turn it off |
| Debug mode | No | Logs in the browser console |

## Permissions

| Permission | Scope |
|------------|-------|
| Injects Scripts | Limited to `https://tracker.castnexo.com.br/script/latest.js` |
| Accesses Global Variables | Configuration variables prefixed with `__GM_`, read and write. Read access is required because `setInWindow` is called with overwrite enabled |

## Privacy and data handling

This template loads an **analytics** script that collects browsing behavior
data (page views, clicks, scrolling, form submissions, session and device data)
and traffic attribution data. It requires a Castnexo account, and the data is
processed under the Castnexo Privacy Policy:
<https://tracker.castnexo.com.br/privacy>.

The site owner is responsible for having the proper legal basis and consent in
place before enabling data collection.

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Author

Developed by Vinicius Castilho, [castnexo.com.br](https://castnexo.com.br)
