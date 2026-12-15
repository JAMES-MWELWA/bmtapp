# bmtApp — Privacy Policy and Remote Configuration

This repository contains the public files used by Business Management Tools
(bmtApp), provided by Kali Lupenga Solutions Limited (KLS).

GitHub Pages hosts the privacy policy and the JSON configuration used by
bmtApp version 1.0.2. This is not the Flutter application source repository.
Supported content, office details and contact numbers can be updated here without rebuilding
the Android app.

## 1. Important links

| Resource | URL |
| --- | --- |
| Privacy policy | https://james-mwelwa.github.io/bmtapp/ |
| Home content JSON | https://james-mwelwa.github.io/bmtapp/home-content.json |
| Office location JSON | https://james-mwelwa.github.io/bmtapp/office-location.json |
| Contact numbers JSON | https://james-mwelwa.github.io/bmtapp/contact-numbers.json |
| Flutter source (1.0.2) | [BMT_APP-VERSION3](https://github.com/JAMES-MWELWA/BMT_APP-VERSION3) |
| BMT website | https://www.bmt.co.zm/ |
| Company website | https://kls.co.zm/ |

The remote configuration features are implemented in the VERSION3 source.
They do not add those features to older installed versions of bmtApp.

## 2. Repository structure

```text
bmtapp/
├── index.html              # Public privacy policy
├── home-content.json       # Explore BMT and optional services
├── office-location.json    # Find us button and office details
├── contact-numbers.json    # Call BMT numbers and visibility
├── images/
│   └── .gitkeep            # Keeps the image directory in Git
└── README.md              # This management guide
```

The home-content configuration currently references `images/appication.jpg`
and `images/application 2.jpg`. Keep the exact filenames and verify live
image delivery after deployment.

## 3. Controlling Explore BMT

Open [home-content.json](home-content.json) to manage the home screen content.

### Show or hide sections

| Setting | Current value | What it controls |
| --- | --- | --- |
| home_content_enabled | true | Master switch for optional home content |
| featured_applications_enabled | true | Explore BMT slideshow |
| services_enabled | false | Our services section |
| announcements_enabled | false | Reserved flag; announcements are not rendered in version 1.0.2 |

Set a flag to true to enable it or false to disable it. These are JSON
booleans, not quoted strings.

To hide all optional home content, set home_content_enabled to false.
To hide only Explore BMT, set featured_applications_enabled to false.
Our services also requires at least one valid enabled entry in the services
array before it can appear.

Keep all four flags and all three arrays in the configuration, even when
a section is disabled. The app expects them to be present.

### Current home content

```json
{
  "home_content_enabled": true,
  "featured_applications_enabled": true,
  "announcements_enabled": false,
  "services_enabled": false,
  "featured_applications": [
    {
      "id": 1,
      "title": "Business Management",
      "description": "Manage your business operations.",
      "image": "images/appication.jpg",
      "enabled": true,
      "display_order": 1
    },
    {
      "id": 2,
      "title": "Financial Management",
      "description": "Manage your business finances.",
      "image": "images/application 2.jpg",
      "enabled": true,
      "display_order": 2
    }
  ],
  "announcements": [],
  "services": []
}
```

### Add, edit, reorder or hide a slide

| Field | Purpose |
| --- | --- |
| id | Identifier for managing the entry; use distinct values for clarity |
| title | Slide title; must not be empty |
| description | Optional explanatory text |
| image | Relative path to an image in this repository's images directory |
| enabled | true to display this item; false to hide it |
| display_order | Integer sorting position; smaller numbers appear first |

To add a slide, append another object to featured_applications and separate
it from the previous object with a comma. Upload the corresponding image
and use its exact filename. To edit a slide, change its title, description
or image path. To reorder slides, change display_order; equal values retain
source order. To hide an individual slide without deleting it, set enabled
to false. To remove a slide permanently, remove its object and correct the
surrounding commas.

The optional services array accepts entries with the same fields.
Announcements are reserved for possible future use and are not shown by
the current app.

### Upload and replace images

1. Open the images directory on GitHub.
2. Select Add file > Upload files.
3. Upload the promotional images (for example, application-1.png).
4. Commit the changes to main.
5. Confirm the matching image path in home-content.json.
6. After Pages deployment, open the public image URL to verify it loads.

Example image URL:
https://james-mwelwa.github.io/bmtapp/images/application-1.png

Use clear, reasonably sized images, preferably with a 16:9 layout to suit
the slideshow's image area. Filenames and letter case must match exactly.
The app accepts HTTPS image URLs within this Pages site's /bmtapp/images/
directory. Avoid linking to external image hosts. A new filename is useful
when replacing an image to avoid showing a previously cached version.

### When does Explore BMT appear?

In version 1.0.2, the app checks the BMT website during loading and waits at
17% for the connection result. After the check succeeds, the slideshow can
appear as soon as valid enabled remote configuration is available, even
before the loading bar reaches 100%.

The slides rotate every two seconds while the app is in the foreground.
Users can swipe or use the previous/next arrows when multiple items exist.
The rotation interval and loading checkpoint are defined in the Flutter
source, not in this repository's JSON.

If a connection check fails, the slideshow is hidden. If the JSON is invalid,
unreachable or disabled, the optional panel is hidden. A failed image
download uses a placeholder. Configuration is held in memory; there is no
persistent offline catalogue. Optional content does not delay website
redirection.

## 4. Controlling Find us

Open [office-location.json](office-location.json).

Current configuration:

```json
{
  "find_us_enabled": true,
  "company_name": "Kali Lupenga Solutions Limited",
  "subtitle": "Business Management Tools",
  "address": "Plot No. 13, Parliament Road\nOlympia Park\nLusaka, Zambia",
  "google_maps_url": "https://maps.app.goo.gl/xJM5Jixje5TkrpCz7?g_st=aw"
}
```

| Setting | Purpose |
| --- | --- |
| find_us_enabled | true shows the button when valid data is available; false hides it |
| company_name | Company name displayed in the popup |
| subtitle | Optional subtitle below the company name |
| address | Office address; use the JSON newline escape for multiple lines |
| google_maps_url | HTTPS Google Maps destination |

To change the office location, edit the address and replace google_maps_url
with the correct Google Maps sharing link. Confirm the link opens the
intended destination before publishing. To temporarily remove the Find us
button, set find_us_enabled to false.

The app retrieves office details when the Contact page opens or the app resumes.
If configuration is unavailable, disabled or invalid, Find us is hidden;
Email BMT remains available, while Call BMT depends on its own configuration. Opening the map is optional
and requires user confirmation. The feature displays a public office address
rather than obtaining the user's device location.

## 5. Controlling Call BMT

Open [contact-numbers.json](contact-numbers.json).

Current configuration:

```json
{
  "call_enabled": true,
  "phone_numbers": [
    {
      "id": 1,
      "name": "MTN",
      "number": "+260966220415",
      "enabled": true,
      "display_order": 1
    },
    {
      "id": 2,
      "name": "Airtel",
      "number": "+260975293730",
      "enabled": true,
      "display_order": 2
    }
  ]
}
```

| Field | Purpose |
| --- | --- |
| call_enabled | Master switch; false hides Call BMT |
| id | Unique positive integer for each contact |
| name | Network or contact name shown in the popup (non-empty, max 100 characters) |
| number | International telephone number: leading + and 7–15 digits, no spaces or extensions |
| enabled | Boolean controlling whether the individual number appears |
| display_order | Nonnegative integer; smaller values appear first, ID breaks ties |

To edit a number or its label, change the number or name field. To add a
contact, append another object to phone_numbers with a new ID and separate
it from the preceding object with a comma. Set enabled to false to hide
one number, or call_enabled to false to hide the whole Call BMT action.
Remove entries to delete them; an empty enabled list also hides Call BMT.
The popup design stays the same, with scrolling available for longer lists.

Commit changes to main and confirm the Pages deployment. Then reopen
Contact or resume the app while online to retrieve the new configuration.
Once version 1.0.2 with this functionality is installed, these supported
edits do not require a new AAB.

### Offline behaviour

The app attempts a fresh download first. On failure, it uses the last
valid snapshot saved privately on Android or in browser localStorage.
A valid disable or empty list replaces the previously saved enabled numbers.
Malformed JSON cannot overwrite the valid cache. Without a valid cache,
Call BMT is hidden. Offline devices cannot learn about remote changes until
their next successful retrieval. Clearing app/browser data removes the
persistent cache; Edge storage is specific to the site origin.

## 6. Updating the privacy policy

The public policy is stored in [index.html](index.html), last updated
13 December 2026 in the current file.

To update it:

1. Open index.html on GitHub and select the pencil icon to edit.
2. Update the relevant policy text inside the HTML.
3. Update the Last updated date when the policy changes.
4. Review the content for accuracy and obtain any necessary company approval.
5. Commit changes and verify the deployed privacy policy page.

Keep index.html at the repository root so the existing policy URL remains
available. README.md is a maintenance guide; editing it does not change
the privacy policy displayed on GitHub Pages.

Before releasing version 1.0.2, review the policy and Play Console Data safety
information against the new remote configuration, image downloads, Maps
and Google Play integrations, local update marker and public contact-number cache. This README does not
modify the existing policy or certify compliance.

## 7. Publishing changes through GitHub

### Edit files in the browser

1. Open https://github.com/JAMES-MWELWA/bmtapp.
2. Select the main branch.
3. Open the file you want to modify.
4. Select Edit this file (pencil icon).
5. Make the changes and check the syntax.
6. Select Commit changes and enter a descriptive commit message.
7. Commit to main if authorized, or follow the repository's pull request process.

### Check GitHub Pages

In Settings > Pages, verify that the configured publishing source includes
the repository root files. If publishing from a branch, the intended source
is main and /(root). Do not change a working publishing configuration
unnecessarily.

Open the Actions tab and check the latest Pages build and deployment.
A successful commit does not by itself confirm that deployment is complete.
After deployment, open the public policy, JSON and image URLs. If the old
content appears, check the deployment revision and try a hard refresh or
private browser window.

### Edit locally (optional)

```powershell
git clone https://github.com/JAMES-MWELWA/bmtapp.git
cd bmtapp
git status
git pull origin main
```

Edit the required files in a text editor, then stage only the intended
changes. For example:

```powershell
git add home-content.json
git commit -m "Update Explore BMT content"
git push origin main
```

Use the appropriate filename for other changes. Never add private signing
keys, passwords, personal data or secret configuration to this public repository.

## 8. Verification checklist

- [ ] GitHub Pages deployment completed successfully.
- [ ] Privacy policy opens at the existing public URL.
- [ ] All three JSON endpoints open and contain valid JSON.
- [ ] Referenced slideshow images are uploaded and load at their public URLs.
- [ ] Master and individual section switches work on version 1.0.2.
- [ ] Slides appear in the intended order and rotate correctly.
- [ ] Find us shows the correct company name, address and Maps destination.
- [ ] Disabling Find us hides only that button.
- [ ] Call BMT shows the correct enabled contacts in order.
- [ ] Contact edits, additions and disable settings appear after refresh.
- [ ] Cached contact numbers remain available offline after a successful download.
- [ ] A successfully retrieved disable remains effective offline.
- [ ] Unavailable remote content does not prevent normal website launch.
- [ ] Restore any switches changed temporarily for testing.

JSON uses double quotes around property names and strings. Do not add
comments or trailing commas. If a feature is missing after a change, check
the flags, required fields, image paths, Pages deployment and connection.
Reopen or resume the app; refresh after a connection failure if necessary.

Repository files have been inspected, but live Pages delivery and Android
runtime behaviour still require testing.

## 9. What cannot be changed from this repository?

Changes to loading timing, the 17% checkpoint, slideshow rotation speed,
button design, app version, Google Play update detection and the update
animation require changes in the Flutter/Android source repository and a
new application build. This repository manages only the public policy and
supported remote content.

## Contact

Kali Lupenga Solutions Limited

- BMT: https://www.bmt.co.zm/
- Company: https://kls.co.zm/
- Email: support@bmt.co.zm
