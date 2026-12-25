![Right-click and translate the whole page. Full-page Google translation for Brave.](screenshots/hero.png)

# Google Translate for Brave Browser

**English** · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md)

**Right-click any page in Brave and translate all of it with Google Translate.** The page stays where it is: same address, same layout, same login. Only the language changes.

**[Download](../../releases)** · [Install](#install) · [Privacy](#privacy-changes)

This is a modified version of Google's official [Google Translate extension](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) (based on v2.0.18). The official extension leaves full-page translation to Chrome's built-in translator, which Brave replaces with its own Brave Translate. This version adds full-page Google translation to the extension itself.

## Translate the whole page

**1. Right-click an empty area and choose *Translate page with Google*.**

![Right-click menu with the Translate page with Google item highlighted](screenshots/right-click-menu.png)

**2. The page is translated in place.** Links stay clickable, even when the word order changes.

| Before | After |
|---|---|
| ![Spanish page before translation](screenshots/page-original.png) | ![The same page translated into English](screenshots/page-translated.png) |

**3. Keep scrolling.** The rest is translated as you reach it, so long pages do not have to finish before you start reading.

**4. Want the original?** Click *Show original* in the corner and the text goes back.

It also handles:

- **Content that loads later,** such as new comments or infinite feeds.
- **Pages you are logged in to.** Nothing is opened through a proxy site.
- **Code and text fields.** They are left alone, so your drafts and code samples stay intact.

<sub>The page screenshots are real. The right-click menu is drawn for illustration.</sub>

## Translate selected text

Select text, right-click and choose *Translate selected text*. The icon that popped up on every selection is gone, and the bubble now takes up to 1,000 characters instead of 250. Longer text opens in Google Translate.

| Selected text | Toolbar popup |
|---|---|
| ![Translation bubble next to the selected text](screenshots/selection.png) | ![Toolbar popup with a translation](screenshots/popup.png) |

## Privacy changes

We found no analytics or ad tracking in the official extension, but it did share more than a translation needs. We removed the following:

| Official extension | This version |
|---|---|
| Bubble and audio requests reveal the site you are on | Sent from the background, without the site name |
| Toolbar popup translations send a Google cookie (`NID`) | No cookie sent |
| Clicking the toolbar icon sends the selected text right away | Text is only placed in the box; nothing is sent until you press Enter |
| Popup font and bubble close icon are loaded from Google | No longer downloaded |

We checked this by recording the extension's network requests in Brave. Browsing, typing and selecting text sent nothing.

**What Google still receives:** the text you translate, your IP address, and the fact that the request comes from an extension. When a Google Translate tab opens, normal Google cookies apply. Do not translate passwords, banking pages or private messages.

## Install

1. Download the zip from [Releases](../../releases) and extract it to a permanent folder.
2. Open `brave://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder that contains `manifest.json`.
4. Turn off the official Google Translate extension if you have it.
5. Open the extension's options, choose your language and save.
6. Reload any tabs that were already open.

There are no automatic updates. To update, replace the files and click the reload icon on `brave://extensions`.

### Optional: hide Brave's own "Translate to…" menu item (Windows)

It can stay in the menu even when Brave Translate is turned off in settings. Run this in PowerShell **as administrator**:

```powershell
reg add "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /t REG_DWORD /d 0 /f
```

Then open `brave://policy` and click **Reload policies**. Brave may now say it is "managed by your organization"; this policy is the reason. To undo it:

```powershell
reg delete "HKLM\SOFTWARE\Policies\BraveSoftware\Brave" /v TranslateEnabled /f
```

## Known limits

- Text inside images, embedded frames (iframes) and `brave://` pages is not translated.
- Each new page has to be translated again from the menu.
- Page translation uses a free Google endpoint with no guarantee. If you see `HTTP 429`, wait a little and click *Try again*.

## Source code and license

The code we wrote is open source under the [MIT License](LICENSE): `sayfa_cevir.js` (page translation), `sayfa_arka.js` (menu and background requests), and our edits, marked `EK` where they add new blocks to the original files.

**The MIT License does not cover Google's files.** The remaining code, icons and the Google Translate name belong to Google LLC. We found no open-source license in the official package.
