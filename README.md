## Version 1.3.15 — 12% lighter colour themes

- Lightened all 20 selectable theme colours by 12% toward white.
- Updated theme picker swatches and status-bar theme colour to match.
- Updated About page and Android version metadata to 1.3.15 (versionCode 46).

## Version 1.3.12 — 30% lighter colour themes and version display fix

- Updated all 20 selectable colour palettes to a 30% lighter tint while preserving theme names and readable text colours.
- Synchronized the About page version display with Android metadata: 1.3.12 (versionCode 45).
- Existing business features, Firebase configuration, authentication, and Firestore collection paths were retained.
- Source ZIP integrity and embedded JavaScript syntax checks passed. Android APK build and device testing remain pending.

## Version 1.3.10 — maintenance verification

- Confirmed the HTML document has one correctly ordered closing `</body>` and `</html>` pair; all late-added styles and scripts are inside the document.
- Updated Android version metadata to 1.3.10 (versionCode 43) and synchronized the About page version at that release.
- Worker list provides Edit details, Archive, and Permanently delete actions. Archive preserves the worker profile and all financial history. Permanent delete removes only the worker profile document; linked salary/payable and payment documents are retained as historical records and are not automatically erased.
- Added a startup console warning when the JavaScript Firebase `appId` is an Android app ID. A Firebase Web App registration and its Web App config are still required for a verified production setup; this cannot be generated from `google-services.json` alone.
- Source checks performed: HTML document structure, inline JavaScript syntax, Android XML parsing, and ZIP integrity. An Android APK build and live Firebase sign-in/sync test were not available in this environment.

## Version 1.3.8 — Whole-app colour theme selection

- Updated Android version metadata to 1.3.8 (versionCode 41).
- Includes 20 selectable palettes in the app colour theme section.
- Theme selection is intended to apply across the app and persist on the device.

## Version 1.3.1 — Worker archive and permanent profile deletion

- Worker actions are now separate: Edit details, Archive, and Permanently delete.
- Archiving marks the worker inactive and keeps the worker's salary, advance, and payment history.
- Permanent deletion removes only the worker profile document. Linked salary and payment records are deliberately retained as financial history.
- A dedicated confirmation dialog explains the effect before either action is performed.
- Android version metadata updated to 1.3.1 (versionCode 39).

## Version 1.2.5 — Profit and sales reports

- Added a Profit menu with Monthly Profit and Yearly Profit pages.
- Added a Sales Reports menu with Monthly Sales Report and Yearly Sales Report pages.
- Each report can be printed or saved as PDF using the Android print dialog.
- Reports use a BABY NEST report-pad heading, the selected month/year, and the report generation date (for example, 30 November 2026).
- Profit is an estimate based on current product cost records and sold item prices, less invoice discounts; changing product costs later can change historical estimates.

## Version 1.2.4 — PDF receipts and email

- Customer due-collection, vendor payment, vendor bill paid-now, and worker payment receipts now use the Baby Nest receipt PDF format.
- After a payment is saved, Android opens the email app with the recipient email and the receipt PDF attached when a valid email is on file; the user reviews and taps Send.
- Receipt previews include Print / Save PDF and Email PDF actions.
- Removed Excel / CSV and generic Share actions from record sections.
- Vendor payments can record advance credit and apply it against future vendor bills.
- Existing financial records are retained.

# Baby Nest Cloud App

Android WebView app + responsive web interface using Firebase Authentication and Cloud Firestore.

## Features
- Customer records are added automatically when an invoice is saved; the Customers page provides search by customer name or phone number, plus edit and safe delete actions.
- Vendor management with add, edit, and safe delete actions. Records linked to invoices, receipts, bills, or payments cannot be deleted, protecting accounting history.
- Username/password login (username is converted to a Firebase email alias)
- Customer and vendor registers
- Product list
- Invoice builder with automatic invoice number/date, line totals, discount, grand total, paid and due
- Sales register and customer payment/due collection
- Vendor bills and vendor payments/due tracking
- Monthly and yearly summaries
- Data isolated by Firebase user account

## Important setup (required before first use)
This project is prepared for Firebase online storage, but it cannot connect until you add your own Firebase project configuration.

1. Create a Firebase project at https://console.firebase.google.com/
2. Add a **Web app** in Project settings and copy its config.
3. Enable **Authentication → Sign-in method → Email/Password**.
4. Create **Cloud Firestore** database.
5. Open `app/src/main/assets/index.html`, find `FIREBASE_CONFIG`, and replace the placeholder values with your Firebase web config.
6. In Firestore Rules, publish the rules from `firestore.rules` in this project.
7. Create the first account using the app's **Create account** option. Use a simple username (e.g. `admin`) and a password. The app maps the username to `username@babynest.local` for Firebase Authentication. Keep the password private.

## Build Android APK using GitHub (phone-friendly workflow)
1. Upload this ZIP contents to a new GitHub repository.
2. Open the repository's **Actions** tab.
3. Run **Build Baby Nest APK** (or push to the main branch).
4. Open the completed workflow run → Artifacts → download `BabyNest-debug-apk`.
5. Extract the artifact and install the APK on Android. Android may ask permission to install apps from that source.

## Local web preview
Open `app/src/main/assets/index.html` in a browser after configuring Firebase. For production, host the assets on Firebase Hosting or another HTTPS host.

## Notes
- This is an initial cloud-connected app source project, not a precompiled APK.
- Firebase configuration and publishing Firestore rules are required.
- The APK is a debug build. A signed release APK requires a private signing key and secure signing configuration.
- Invoice numbers are generated per account using a Firestore counter transaction.

## UI update
- Pastel Baby Nest launcher icon assets included for Android densities and adaptive icon.
- Animated login entrance, gentle logo float, page fade/slide transitions, button feedback and responsive phone layouts.
- Respects Android reduced-motion preference in the web interface.


## Version 2.0 UI refresh
- Added responsive collapsible side navigation (drawer on phones, fixed sidebar on larger screens).
- Refreshed dashboard cards, forms, tables, typography, spacing and color system.
- Added signed-in account chip and sign-out action.
- Preserved the existing Firebase collections and business workflows.
- Firebase project credentials are still required before cloud login and sync can work.


## Firebase project configuration — action still required

The supplied Android Firebase file is `app/google-services.json` for project `babynest-accounts` and Android package `com.babynest.accounts`. The JavaScript configuration in `app/src/main/assets/index.html` currently reuses the Android `mobilesdk_app_id` (`...:android:...`). That is not a valid substitute for a Firebase Web App registration. The app now logs a clear console warning when it detects this mismatch.

To complete Firebase setup safely:
1. Open Firebase Console and select the existing project `babynest-accounts`.
2. Open Project settings → General → Your apps → Add app → Web (`</>`).
3. Register the Baby Nest WebView client (you do not need to create a new Firebase project).
4. Copy the Web App configuration Firebase displays. Replace the complete `FIREBASE_CONFIG` object in `app/src/main/assets/index.html` with those exact values. Do not use the Android `mobilesdk_app_id` as the JavaScript `appId`.
5. In Authentication → Sign-in method, enable Email/Password. In Firestore Database, create/confirm the database and publish this project's `firestore.rules`.
6. Test account creation, sign-in, sign-out, and data sync using a test account before using live business records.

This final Web App registration cannot be completed from the ZIP: it requires access to the owner's Firebase Console. Do not share passwords or private service-account keys. The Firebase Web API key in client config is not a service-account secret.


## Update 1.1.0 — requested improvements
- Sign-in view no longer displays the app header; account email and sign-out are in the sidebar.
- Added page back navigation and Android device-back handling.
- Customer/vendor records can be permanently deleted when they have no linked transactions; records with linked financial history are archived from active lists to preserve accounting history.
- Added customer, vendor, product, invoice, receipt, bill and payment search fields.
- Invoice print layout includes Baby Nest branding, the requested thank-you message and signature lines; CSV export and share are available.
- Receipt, vendor bill and vendor payment rows have print/PDF, CSV and share actions.
- Added About this software details and copyright attribution to Shahoad Hossain.
- Enabled Firestore offline persistence where the WebView/browser supports IndexedDB; Firestore queues writes for later synchronization after reconnection.

**Security note:** Passwords are not stored as plain text by the app. The sign-in form supports the browser/device password manager through standard username and current-password autocomplete, while Remember me persists the Firebase sign-in session and username.


## Version 1.2 additions
- Slide-out navigation drawer on desktop and mobile; signed-in email is displayed in the drawer footer.
- Invoice printing uses an in-app preview (no popup window); Back to invoice returns to the invoice form. Android opens the native system print / Save as PDF dialog.
- Save invoice as a real PDF using Android native Print / Save as PDF. Excel/CSV remains available as a separate export option; full JSON data backup is saved directly to device storage using Android document picker (SAF).
- Device exports are user-selected locations; the app does not silently write into private or public folders.


## Version 1.2.0 – invoice customer and email improvements

- The New Invoice page now accepts customer name, phone number and email directly; the previous customer search and selection controls have been removed from that page.
- Saving an invoice automatically creates the customer in the Customers list, or updates an existing customer matched by email or by name and phone. Customer email is stored and can be edited in the customer editor.
- If an email address is entered, Baby Nest opens the device's configured email app with the customer address, subject `<invoice number> - Invoice Copy`, and a readable invoice breakdown in the message body. The user must review and press Send.
- This is an email draft workflow, not background email delivery. The sender address is the account selected/configured in the user's email app; Android does not allow a `mailto:` link to force a From address. The invoice details are included in the email body; no PDF attachment is automatically attached.


## Version 1.3.0 – app preferences
- Added an App Settings page in the sidebar.
- Added English and Bangla language preferences for the settings screen and main navigation.
- Added Light, Dark, and Follow system color modes.
- Preferences are saved locally on the device and applied immediately; business records and Firebase data are not changed.


## Version 1.4.4 — customer register update
- Removed the manual Add customer form and button from the Customers section.
- Customers continue to be created automatically when an invoice is saved.
- Customer register search now matches customer name and phone number only.
- Updated Android version metadata to 1.4.4.

## Version 1.4.4 — Customer due collection
- Customer due collection now searches invoice records by customer name, invoice number, or mobile number.
- Customer and contact details are sourced automatically from saved invoices; no separate customer entry is needed in the collection screen.
- Only invoices with an outstanding balance are listed. Collections cannot exceed the selected invoice's remaining due.
- Each collection is saved with a receipt number and linked to the customer and invoice. The invoice's remaining due is updated and receipt history is searchable by receipt number, customer, mobile, and invoice.


## Version 1.4.5 — one-step invoice save and print
- Replaced separate invoice Save, Print/PDF, Excel/CSV download, Save PDF, and Share actions with one **Save Invoice & Print** button.
- The button validates and saves the invoice and customer record first, then opens the invoice print flow so the user can print or choose Save as PDF.
- Kept the Back to sales action.
- Updated Android version metadata to 1.4.5.


## Version 1.4.6 — product and size price lookup

- Added a Size field to product records. Add each size as its own product variant with its own selling price.
- Invoice item rows now provide product-name and size suggestions from the saved product list.
- Selecting/typing a matching product name and size automatically fills its selling price and recalculates the line total.
- Invoice print/PDF and saved sales records include the selected size.
- Existing products without a size remain supported; their price fills automatically when the product name has a single size-less record.


## Version 1.4.7 — predefined clothing sizes
- Product size selection now offers 1-3Y, 4-5Y, 6-7Y, 8-9Y, and 10-11Y.
- Invoice size suggestions continue to use the sizes saved with each product, and matching product/size selection fills the saved selling price.


## Version 1.4.8 — product size correction
- Updated the first clothing size option from 1-3Y to 2-3Y.
- Product size options are 2-3Y, 4-5Y, 6-7Y, 8-9Y, and 10-11Y.


## Version 1.4.9 — invoice reprint and sales register printing
- Added a Reprint invoice action to each saved sales-register row. It recreates the invoice from the saved sale record, including customer, items, size, quantities, prices and totals.
- Added Print Sales Register at the top of the Sales Register page. It prints the currently filtered rows with invoice/date/customer and grand total/paid/due totals.
- Both print views use the in-app print preview and Android print dialog, where the user can select a printer or Save as PDF.


## Version 1.0.1 — clearer sign-in warnings
- Added a visible warning on the sign-in page for missing credentials and incorrect email/username or password.
- Added friendly messages for invalid email, disabled accounts, too many attempts, and network errors.
- Sign-in accepts either the account email address or the existing username format.
- Updated the displayed app version to 1.0.1. Android versionCode is 13 so this remains an upgrade over the previous build.
## Sign-in update — full email address required (Version 1.0.1)

The sign-in screen now accepts a full email address and password only. Username-only sign-in and automatic username-to-email conversion have been removed. Account creation also requires a valid full email address and a password of at least 6 characters. The Remember me option stores the email address only; it never stores the password. Existing Firebase accounts must sign in using the email address registered with Firebase Authentication.


## Customer receipt and navigation fixes
- Customer due collections now validate and save the receipt and invoice balance together in Firestore, prevent double submission, refresh the receipt history, and open a formatted receipt preview for printing or PDF saving.
- Receipt history includes a dedicated Print receipt / PDF action.
- Customer receipt printing now uses the in-app print preview rather than a popup window, improving Android WebView compatibility.
- The toolbar Back button and Android device Back action now return to the previous valid app section and close the print preview when it is open.
- App display version remains 1.0.1; Android versionCode incremented to 14 for update installation.


## Version 1.0.2 — vendor payment receipt, email and return navigation
- After a vendor payment is successfully saved to Firestore, Baby Nest immediately opens the saved Vendor Payment Receipt preview.
- The preview provides Print / Save PDF, Email Receipt (when the vendor has an email address), and Back to previous page actions together.
- Vendor Payment History retains Print receipt / PDF and Email receipt actions so older receipts can be printed, saved, or emailed again.
- Email Receipt opens a prefilled email draft addressed to the vendor. The user must review and press Send in their email app; the app does not silently send email.
- The receipt printout includes receipt number, payment date, vendor contact, bill number, payment method, amount paid, and signature lines.
- The preview Back button closes the preview and reveals the page that opened it. The app toolbar Back and Android device Back continue to navigate to the previous app section.
- Display version updated to 1.0.2; Android versionCode incremented to 15.
- Validation performed: JavaScript syntax and ZIP integrity. The APK has not been built or physically device-tested.


## Invoice PDF email (no SMTP or Firebase deployment)

On Android, when a new invoice is saved with a valid customer email, Baby Nest generates the invoice PDF on the device and opens the Android email chooser. Gmail or another installed email app receives a prepared message with the customer's address, subject, message body, and PDF attachment. The user chooses their email account, reviews the message, and taps **Send**. The sender is the account selected in that email app; Baby Nest does not need Gmail App Passwords, SMTP secrets, or a Firebase Cloud Function.

Saved invoices can also be resent from **Sales Register → Email PDF** or the saved invoice preview. The same chooser opens with the saved invoice PDF attached.

On non-Android browser use, Baby Nest opens a mail draft with the recipient and invoice details. Browser use cannot automatically attach a locally generated PDF; attach the saved invoice PDF manually before sending.

## Update 1.0.3 — invoice stock and PDF email
- Invoice product selection now lists sizes for the selected product and shows available stock for each size.
- Invoice saving validates requested quantities against inventory; stock deductions are transaction-checked to avoid selling more than the available quantity.
- Printed invoices show Baby Nest phone (01622246048), email (babynest0007@gmail.com), and address (Uttara, Dhaka, Bangladesh).
- Android invoice PDF email now uses the email app selected by the user, with the PDF attached; no Firebase email function or SMTP secrets are needed.



## Update 1.0.4 — dashboard cleanup
- Removed the Reports shortcut from the dashboard Quick Actions and the dashboard chart View reports link. The Reports & analytics page remains available from the sidebar.
- The current dashboard source did not contain a Recent Sales panel, so no other dashboard section was removed.
- Android versionCode incremented to 17 and versionName updated to 1.0.4.


## Update 1.0.5 — product and inventory management
- Removed the fixed/predefined product size chart. New products accept custom sizes entered as comma- or line-separated values; each size is stored as its own inventory variant.
- Product records include stock unit, selling price, cost price, opening stock per size, and low-stock alert level.
- Added searchable restocking for all existing product variants; restocking adds the received quantity to current stock.
- Added a full product editor for name, size, unit, selling price, cost price, current stock (including setting stock to zero), and low-stock threshold.
- Added product deletion with confirmation; past invoice/sales history remains stored.
- Product list now has its own vertically scrollable area, sticky column headings, and scroll up/down controls.
- Updated Android version metadata to 1.0.5 (versionCode 18).


## Reports & Analytics (v1.0.6)

The Reports & Analytics page includes selectable date ranges, sales and estimated gross-profit summaries, monthly sales/profit totals, top-selling products, inventory status and stock cost value, customer purchase/receipt balances, and vendor purchase/payment balances. Reports can be printed or saved as PDF using the device print dialog, or exported as CSV for Excel. Profit is estimated using the current product cost records; historical cost changes are not versioned.

## Version 1.0.8 - Product list delete action
- Added a clearly visible dedicated **Delete product** button in each Product List row, separate from Edit and Restock actions.
- Deletion asks for confirmation twice and identifies the exact product size/variant before removing it from Firestore inventory.
- Past invoices and sales history are retained; only the selected product inventory record is deleted.
- Android versionCode incremented to 21 and versionName updated to 1.0.8.


## Version 1.0.9
- Removed the Monthly Sales & Profit Chart from the dashboard. The separate Reports & Analytics page remains available.


### Version 1.1.0 dashboard update
- Confirmed the Monthly Sales & Profit Chart is not rendered on the dashboard; removed its unused dashboard chart styling. The Reports & Analytics page remains available.


## Version 1.1.1
- Fixed Android WebView JavaScript alert and confirmation dialogs. Product deletion now displays both confirmation steps in the Android app and only proceeds after the user confirms both.


## Version 1.1.2 — permanent product deletion fix
- Replaced browser-native JavaScript confirmation pop-ups for product deletion with an in-app confirmation dialog, improving reliability in Android WebView.
- The user must explicitly select **Yes, permanently delete**; Cancel leaves the product unchanged.
- On successful Firestore deletion, the product is removed from the local Product List immediately and the app refreshes its cloud data.
- Past invoices and sales history are retained. Firebase permissions and a working connection are still required for the cloud delete to succeed.
- Android versionCode incremented to 25 and versionName updated to 1.1.2.


## Version 1.1.4 — invoice email follow-up
- Removed the SMTP-based Firebase email function and its deployment requirements.
- New invoices with a valid customer email open the Android email app chooser with a generated invoice PDF attached. The user chooses their email account and taps Send.
- Saved invoices can be emailed again from Sales Register or the invoice preview, with the PDF attached.
- Added Android FileProvider sharing for a generated invoice PDF. Browser-only use opens a mail draft; attach the saved PDF manually.
- Android versionCode 27; versionName 1.1.4.


## Version 1.1.6
- Moved Vendor bills and Vendor payments into an expandable submenu under the Vendor sidebar option. Vendor list remains accessible from the Vendor parent option.

## Version 1.1.7
- Vendor Payments now displays the selected vendor's total outstanding balance.
- Payment entry validates that a payment does not exceed the vendor's outstanding balance.
- Vendor payment receipts show the outstanding balance before payment and the remaining balance after payment.

## Version 1.1.8 — Worker management and payments
- Added a Worker sidebar menu with Worker list, Worker payable / salary, and Worker payments pages.
- Added worker profiles with full name, phone, email, address, role, joining date, monthly salary and notes; profiles can be edited.
- Worker profiles with financial history are archived on delete so salary and payment records remain available; profiles without history can be permanently deleted.
- Added payable entries by salary month/description, with optional partial payment at entry.
- Added worker outstanding balance calculations, payment validation, payment history and printable Worker Payment Receipts showing balance before payment, amount paid and remaining due.
- Included worker profiles, payable records and payments in device backup export.
- Android versionCode 31; versionName 1.1.8.


## Version 1.1.9
- Simplified Worker add/edit forms to exactly five fields: worker name, job title, phone, email, and address.
- Worker list now displays those five details alongside payable, paid, and remaining due totals and edit/delete actions.
- Existing worker payable and payment history features retained.


## Version 1.2.0 — Smooth navigation menus
- Standardized Vendor and Worker dropdown menus with smooth expand/collapse animation.
- Parent menu buttons now toggle their submenus without unexpectedly forcing them open.
- Added Vendor List as a submenu item so the vendor list remains directly accessible.
- Kept submenu active-state behavior for Vendor Bills, Vendor Payments, Worker List, Worker Payable/Salary, and Worker Payments.


## Version 1.2.1 — offline session and cached data handling
- Wait for Firestore offline persistence initialization before loading signed-in account data.
- Read previously cached Firestore records when the device is offline, and fall back to cache if a server read fails.
- Keep the signed-in app open if a refresh fails, and refresh account data when connectivity returns.
- Clarified that first-time sign-in and signing in again after sign-out require internet; offline use is for an already authenticated, remembered session and previously synced data.
- Android versionCode 34; versionName 1.2.1.


## Version 1.2.2 — worker advance payments
- Worker payment / due payment now accepts partial, full, and advance payments, including when the worker has no outstanding due.
- Any payment amount above the current due is recorded as an advance credit and offsets future worker payable entries.
- Worker payment receipts show due before/after payment and advance balance before/after payment.
- Worker list totals include advance balance; payment history includes advance balance after each payment.
- Android versionCode 35; versionName 1.2.2.


## Version 1.2.3
- Worker payable / salary entry now includes a worker-name balance summary with total payable, total paid, remaining due, and advance payment balance.
- Displays combined remaining due and combined advance balance across workers.
- Includes archived workers in the balance summary so historical balances remain visible.
- Android versionCode incremented to 36.


## Version 1.3.11 — lighter colour palettes
- Lightened all 20 app colour-theme primary colours by approximately 12% toward white while preserving each theme's colour identity.
- Updated the palette swatches and theme-specific secondary accents to match.
- No business data, Firebase configuration, authentication, or Firestore collection paths were changed.



## Automatic Android updates (v1.3.19)

The Android app checks this public metadata file when it starts:
`https://raw.githubusercontent.com/kiddocartoons93-cell/babynest-releases/main/latest.json`

For each release, publish a `latest.json` file in the **main branch** of the public `babynest-releases` repository. Its format is:

```json
{
  "versionCode": 51,
  "versionName": "1.3.19",
  "apkUrl": "https://github.com/kiddocartoons93-cell/babynest-releases/releases/download/v1.3.19/BabyNest.apk",
  "releaseNotes": "Initial automatic update support."
}
```

Attach the APK to a GitHub Release using the exact asset filename `BabyNest.apk`. The `apkUrl` must point to that public release asset. Increase `versionCode` for every future release and set `versionName` to the displayed version. The app only accepts APK URLs under this configured repository's GitHub Releases download path.

When a newer version is found, the app displays a prompt, downloads the APK, and opens Android's package installer. Android may ask the user to allow installs from Baby Nest. The app does not silently install updates.

**Important migration and signing requirements:** versions installed before v1.3.19 do not contain this update checker, so they must be updated once manually to v1.3.19 before future in-app update prompts can work. Android will only install an update over an existing app if the APK uses the same application ID (`com.babynest.accounts`) and is signed with the exact same signing certificate as the installed app, with a higher `versionCode`. Keep the original signing keystore safe; do not commit it or its password to GitHub. The repository's current workflow builds a debug APK, which is not automatically suitable for updating an app signed with a different key.
