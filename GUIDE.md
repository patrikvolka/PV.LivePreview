# Live Preview (PV.LivePreview) – administrator guide

**English** · [Čeština](NAVOD.md)

**Live Preview** shows how a page, article or other content item will look on the website while you edit it, before
you save it. The preview refreshes by itself shortly after every change in the form. You can switch between a mobile,
tablet, laptop and large monitor.

The preview **never saves or publishes anything**. Changes reach the website only after you save and publish the item
as usual.

Installation and technical details for developers are in [README.md](README.md).

---

## 1. Enabling the module

1. Open **Tools → Features** (**Configuration → Features** if your website uses the older menu layout).
2. Find **PV Live Preview** and click **Enable**.

At first, the preview is **disabled** for all content types. Enable it for the types you want (chapter 2).

## 2. Enabling the preview for content types

### Several types at once (recommended)

1. Open **Design → Content Definition → Live Preview**.
2. Tick the content types that should have the preview (for example Page, Blog Post, Project). **Select all** ticks
   all of them.
3. In **Position for the selected content types**, choose **Right Side**, **Left Side**, **Bottom** or
   **Disabled (None)**.
4. Click **Apply to selected**.

The table shows the current position of each type. The **Edit type** link opens the detailed settings.

> The preview is useful only for types that have their own page on the website or appear in a list. Leave it disabled
> for widgets, menus and similar types.

### Detailed settings of one type

Open **Design → Content Definition → Content Types**, edit the type and find the live preview section:

| Field | What to enter |
| --- | --- |
| **Live Preview Position** | *Disabled (None)*, *Left Side*, *Right Side* or *Bottom*. On a wide monitor, the right side is the most convenient. |
| **Devices shown in the toolbar** | Which devices the panel offers (Fluid, mobile, tablet, laptop, desktop, custom size). At least one device must remain, either a built-in or a custom one. |
| **Custom devices** | Your own devices, one per line in the format `Name; width x height`, for example `Galaxy S20; 412x915`. At most 10, sizes 200–3840 px. |
| **Default device** | The device shown until the user picks another one. The default is the laptop. |
| **Update delay (ms)** | How long to wait after the last change before the preview is refreshed (100–5000, default 600 = 0.6 s). Increase it for demanding pages. |
| **Hidden when the editor is opened** | The preview is rendered only after the user shows it. For types whose page renders slowly. |

Save the content type.

## 3. Using the preview while editing content

Open a content item for editing. The preview panel appears next to the form (or below it). The toolbar at the top
contains:

| Control | Purpose |
| --- | --- |
| **Devices** (icons) | Switches between Fluid (the whole panel), mobile, tablet, laptop, desktop and custom devices. |
| **Custom size** | Enter the width and height of the device you want to test. |
| **Rotate** | Portrait or landscape for mobile and tablet. For a custom size, it swaps the width and height. |
| **Scale** | The device fitted to the panel, or its real size (100 %) with scrollbars. |
| **Detail / Summary** | The page of the item, or how the item looks in a list (for example an article card on a blog). |
| **Automatic update** | When turned off, the preview is refreshed only with the **Refresh preview** button. Useful when writing long texts. The button turns yellow when the form contains changes that are not shown yet. |
| **Scroll to changes** | After each update, the preview scrolls to the place you changed and briefly highlights it. |
| **Fullscreen** | The preview over the whole screen. Press Esc to return. |
| **Open in a separate window** | The preview in its own window, for example on a second monitor. The form gets the full width. Closing the window returns the preview to the panel. |
| **Hide Live Preview** | Hides the panel. Bring it back with the **Show Live Preview** button in the bottom right corner. |
| **Help** | A description of all functions right in the admin. |

If the panel is on the left or right, drag its edge to change the width; double-click it to restore the default. If it
is at the bottom, drag its bottom right corner to change the height. The bar under the toolbar shows the time of the
last update, the server speed and the language of the preview.

The browser remembers your choices (device, scale, hidden panel…), so you do not have to set them again.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Alt+Shift+L | hide / show the preview |
| Alt+Shift+1 to 9 | switch the device (in the order of the buttons) |
| Alt+Shift+O | rotate the device |
| Alt+Shift+0 | scale: fit to panel / 100 % |
| Alt+Shift+D | Detail / Summary |
| Alt+Shift+Enter | fullscreen |
| Alt+Shift+R | refresh the preview |
| Alt+Shift+W | separate window / return to the panel |
| Esc | exit fullscreen |

### What works differently than on the website

- Links open in a new tab, so the preview stays in place.
- Forms (for example a contact form) cannot be submitted in the preview.
- Google Analytics and Google Tag Manager from Orchard Core are not loaded in the preview, so it is not counted as
  a visit. The cookie banner of the PV.GoogleConsent2Module module is not shown either.
- Multilingual content is shown in the language of the item.

## 4. Who can use the preview

| Permission | What it allows |
| --- | --- |
| **Use Live Preview when editing content** | Seeing the preview in the editor. By default, the **Administrator**, **Editor**, **Author** and **Contributor** roles have it. The user must also be allowed to edit the item. |
| **Edit Content Types** | Setting up the preview for content types, including the **Live Preview** page in Content Definition. Usually only **Administrator**. |

You can change permissions in **Access Control → Roles** (**Security → Roles** in the older menu layout). To turn the
preview off for a role (for example because of server load), remove the first permission from it.

## 5. Common problems

| Problem | Solution |
| --- | --- |
| The preview does not appear in the editor at all | The content type has the position *Disabled (None)* (chapter 2), or your role does not have the **Use Live Preview when editing content** permission. Also check whether it is hidden: the **Show Live Preview** button would be in the bottom right corner. |
| There is a yellow bar with errors above the preview | The content contains errors (for example, another item already uses the URL). The preview is shown, but the item cannot be saved until you fix them. |
| "Your session has expired" | Reload the page and sign in again. Copy your unsaved changes before reloading. |
| "You do not have permission to preview this content" | Your role is not allowed to edit this item, or does not have the preview permission. |
| The separate window does not open | The browser blocked a pop-up window. Allow pop-up windows for this website. |
| The preview refreshes slowly or puts load on the server | Increase **Update delay (ms)** for the type, turn on **Hidden when the editor is opened**, or turn off **Automatic update** while writing. |
| The preview looks different from the website after saving | Check that you also published the item after saving it. If the difference remains, send the developer the page address and a description of the difference. |
