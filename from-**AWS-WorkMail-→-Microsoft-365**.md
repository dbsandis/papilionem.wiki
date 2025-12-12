
Below is a **concrete, step-by-step plan** to move the three mailboxes:

* **[[bfisher.sanders@papilionem.org](mailto:bfisher.sanders@papilionem.org)](mailto:bfisher.sanders@papilionem.org)**
* **[[dbsandis@papilionem.org](mailto:dbsandis@papilionem.org)](mailto:dbsandis@papilionem.org)**
* **[[admin@papilionem.org](mailto:admin@papilionem.org)](mailto:admin@papilionem.org)**

…from **AWS WorkMail → Microsoft 365**, **without losing mail**.

Because it’s only 3 users, we’ll use a **simple, robust method**:

> **Classic Outlook with both accounts added**, then copy everything from WorkMail → Microsoft 365, and *then* switch the domain’s MX to Microsoft.

This avoids the flaky built-in IMAP migration (which often fails with WorkMail) and third-party tools. ([[Reddit](https://www.reddit.com/r/Office365/comments/usxucd/migration_from_aws_workmail_to_m365_imap_error/?utm_source=chatgpt.com)][1])

---

## Phase 0 – Big-picture & safety

**Goal:** End state is:

* Domain **papilionem.org** hosted in DNS as it is now (likely Route 53 or your registrar),
* MX records point to **Microsoft 365**,
* All three users use **Microsoft 365 mailboxes**, accessible from **new Outlook** and Outlook on the web.

**Safety guarantees:**

1. **Don’t delete WorkMail yet.** We’ll keep the AWS organization and users in place until you’ve confirmed *all* data is in Microsoft 365 and new mail is flowing there.
2. **Use classic/legacy Outlook for the migration.**

   * WorkMail is not supported by “new Outlook” but *is* supported by classic Outlook / Outlook in legacy mode. ([[AWS Documentation](https://docs.aws.amazon.com/workmail/latest/userguide/outlook-client.html?utm_source=chatgpt.com)][2])
   * New Outlook also **can’t yet import PSTs or calendar/contacts directly**, so we’ll use classic Outlook to move data. ([[Microsoft Support](https://support.microsoft.com/en-us/office/import-email-contacts-and-calendar-from-an-outlook-pst-file-431a8e9a-f99f-4d5f-ae48-ded54b3440ac?utm_source=chatgpt.com)][3])

---

## Phase 1 – Prepare Microsoft 365 & add papilionem.org

You said you already have Business 365 licenses. We’ll:

1. **Sign into the Microsoft 365 admin center**

   * Go to the admin portal with your global admin account:
     `https://admin.microsoft.com`

2. **Add the domain `papilionem.org`**

   * In the left menu: **Settings → Domains → Add domain**. ([[Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/setup/add-domain?view=o365-worldwide&utm_source=chatgpt.com)][4])
   * Enter **papilionem.org** and click **Next**.
   * Choose **Add a TXT record to the domain’s DNS records** (recommended).
   * Microsoft 365 will show you a TXT record like:
     `TXT  @  MS=msXXXXXXXX`
   * In your DNS host (likely **Route 53** or your registrar):

     * Go to DNS/Zone editor.
     * Add that TXT record exactly as shown.
   * Back in Microsoft 365, click **Verify** once DNS has propagated. (TXT verification doesn’t affect your existing email flow at WorkMail.) ([[Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider?view=o365-worldwide&utm_source=chatgpt.com)][5])

3. **When asked how to manage DNS**, choose:

   * **“I’ll manage my own DNS records”** (or similar wording). ([[IONOS](https://www.ionos.co.uk/help/domains/connecting-a-domain-with-microsoft-365-from-a-third-party/authenticating-your-domain-for-microsoft-365-using-a-txt-record/?utm_source=chatgpt.com)][6])
   * This lets you **delay changing MX records** until we’re ready to cut over.

At this stage, your domain is verified in Microsoft 365, but **mail still flows to AWS WorkMail**.

---

## Phase 2 – Create Microsoft 365 users & mailboxes

In the Microsoft 365 admin center:

1. Go to **Users → Active users → Add a user**.
2. Create **three users**, each with an Exchange-enabled license:

   * `bfisher.sanders@papilionem.org`
   * `dbsandis@papilionem.org`
   * `admin@papilionem.org`
3. Assign each user a **Business** plan that includes **Exchange Online** (e.g., Business Standard).

Result: you now have **empty M365 mailboxes** ready to receive data.

---

## Phase 3 – Connect Outlook to AWS WorkMail & M365 (per user)

You’ll do this once per user account on a machine running **classic/legacy Outlook** (not “new Outlook”).

### 3.1 Make sure WorkMail is fully synced

On a workstation where Outlook is already talking to AWS WorkMail:

1. Open **classic Outlook** (the older desktop client you’ve been using).
2. Confirm each profile’s **Cached Exchange Mode** is set to sync “All” mail:

   * File → **Account Settings → Account Settings…** → double-click the WorkMail account → ensure **“Use Cached Exchange Mode”** is on and the slider is set to **All**.
3. Leave Outlook open long enough for the status bar to show **“All folders are up to date”**.

Do this for **each AWS WorkMail mailbox**.

### 3.2 Add the new Microsoft 365 mailbox into the same Outlook profile

Still in classic Outlook:

1. **File → Account Settings → Account Settings… → New…**
2. Add the **Microsoft 365** user account (e.g. `dbsandis@papilionem.org`) using the Microsoft 365 credentials you created in Phase 2.
3. Outlook will auto-discover the Exchange Online mailbox and add it.

You should now see **two sets of folders** in Outlook:

* One under the **AWS WorkMail** account
* One under the **Microsoft 365** account

Repeat for **bfisher.sanders** and **admin** on whichever machine you use for them (you can also do all three from one admin machine if you have their passwords).

---

## Phase 4 – Copy all data from WorkMail → Microsoft 365

This step actually migrates the content. We’ll **copy/move in Outlook**, preserving hierarchy and including calendar, contacts, tasks, etc.

> For *no-risk* migration, I recommend **Copy** first (drag while holding **Ctrl**), not Move. Once you’re happy, you can delete the originals later.

For each user:

1. In Outlook’s folder list, expand the **WorkMail account** and the **Microsoft 365 account**.
2. For *mail*:

   * Right-click the **Inbox** under WorkMail → **Copy Folder…**
   * In the dialog, select the **Inbox under the Microsoft 365 mailbox** as the destination.
   * Repeat for **Sent Items**, **Drafts**, and any **custom folders**.
   * Alternatively: drag-and-drop folders from WorkMail → Microsoft 365 while holding **Ctrl** to copy.
3. For **Calendar**:

   * Go to the Calendar view.
   * Choose the WorkMail calendar.
   * Use **View → Change View → List**.
   * **Ctrl+A** to select all items, then **drag them to the Microsoft 365 calendar** in the left pane (or right-click → Move → Copy to Folder → [M365 Calendar]).
4. For **Contacts**:

   * Go to People view.
   * Select the WorkMail Contacts folder.
   * **Ctrl+A** to select all, then drag to the Contacts folder under the Microsoft 365 mailbox.
5. For **Tasks / Notes (if used)**:

   * Same process: switch to Tasks / Notes, select all, drag to the equivalent folder in the Microsoft 365 mailbox.

Let Outlook sync; you should see the **Send/Receive** status for the Microsoft 365 account showing progress. When done, the folders under the M365 account should have the same items/counts as WorkMail (or very close; there may be a few items still syncing for a bit).

> At this point you already have a **full copy** of each mailbox in Microsoft 365, but **new incoming mail is still going to WorkMail** until we change DNS.

---

## Phase 5 – Optional: Create a PST backup (belt-and-suspenders)

This step is optional but gives you a comfort-blanket backup per user.

From classic Outlook, for each user:

1. File → **Open & Export → Import/Export**.
2. Choose **“Export to a file” → Next**.
3. Choose **“Outlook Data File (.pst)” → Next**.
4. Select the **Microsoft 365 mailbox root** (the top line with the email address), tick **“Include subfolders”**, click **Next**.
5. Choose a location and filename like `dbsandis-m365-backup.pst` and click **Finish**. ([[Microsoft Support](https://support.microsoft.com/en-us/office/export-emails-contacts-and-calendar-items-to-outlook-using-a-pst-file-14252b52-3075-4e9b-be4e-ff9ef1068f91?utm_source=chatgpt.com)][7])

Now you have a PST archive of the migrated mailbox as well.

---

## Phase 6 – DNS cutover: point papilionem.org mail to Microsoft 365

Once you’re happy that all historic data is present in Microsoft 365, it’s time to send *new* mail there.

1. In **Microsoft 365 admin center → Settings → Domains → papilionem.org**, complete the domain setup wizard so it shows you the **DNS records** you need:

   * **MX**: something like `papilionem-org.mail.protection.outlook.com`
   * **CNAMEs** for autodiscover, etc.
   * **TXT**/SPF, maybe DKIM/CNAMEs later. ([[Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider?view=o365-worldwide&utm_source=chatgpt.com)][5])
2. In your DNS host (Route 53 or registrar), update:

   * Change the **MX record** from AWS WorkMail to the Microsoft 365 MX value.
   * Add/update the **autodiscover** CNAME and any other required records shown in the wizard.
3. Save the DNS changes.

After DNS propagation (usually minutes to a couple hours):

* New mail for `*@papilionem.org` will start landing in **Microsoft 365** mailboxes.
* You can confirm in Outlook on the web for each user: `https://outlook.office.com`.

**Tip for zero loss:**
Wait a few hours, then log into AWS WorkMail web client for each user and check if any **new messages arrived after you copied everything**. If you see stragglers:

* Add both accounts to Outlook again (if needed) and **drag those final messages across**, or
* Copy them manually (forward with full headers, etc., if very few).

---

## Phase 7 – Switch clients to the new environment

Now that M365 is the authority for papilionem.org:

1. **Desktop Outlook (new or classic):**

   * On each user’s PC, you can now set up **new Outlook** using their Microsoft 365 account — that’s fully supported.
   * Or keep using classic Outlook but remove the old WorkMail profile and make the **Microsoft 365 account the only/primary**.
2. **Mobile devices (phones, tablets):**

   * Remove the old WorkMail/Exchange account.
   * Add the **Microsoft 365** account (usually “Microsoft 365” / “Exchange” option; sign in with the same credentials).
3. **Web access:**

   * Users can now just go to: **[https://outlook.office.com/](https://outlook.office.com)** and sign in with their papilionem.org account.

Keep WorkMail active for a week or two so you can double-check nothing is missing, then you can safely **delete the WorkMail organization / users** if you’re done with AWS email entirely.

---

## Quick checklist per mailbox

For each of:

* `bfisher.sanders@papilionem.org`
* `dbsandis@papilionem.org`
* `admin@papilionem.org`

Do you have:

* [ ] Microsoft 365 user + license assigned
* [ ] AWS WorkMail + M365 mailbox both in classic Outlook
* [ ] Mail folders copied over
* [ ] Calendar items copied over
* [ ] Contacts & tasks copied over
* [ ] (Optional) PST backup of the new M365 mailbox
* [ ] Confirmed new mail is landing in Microsoft 365 after MX change
* [ ] Verified no left-over items sitting in WorkMail

If you’d like, next step I can:

* Draft the **exact DNS records** you’ll likely see (MX/SPF/autodiscover) and
* Give you a **one-page “runbook”** you can print that condenses this into a checklist for migration weekend.

[1]: https://www.reddit.com/r/Office365/comments/usxucd/migration_from_aws_workmail_to_m365_imap_error/?utm_source=chatgpt.com "Migration from AWS WorkMail to M365 - IMAP error"
[2]: https://docs.aws.amazon.com/workmail/latest/userguide/outlook-client.html?utm_source=chatgpt.com "Setting up Microsoft Outlook clients for Amazon WorkMail"
[3]: https://support.microsoft.com/en-us/office/import-email-contacts-and-calendar-from-an-outlook-pst-file-431a8e9a-f99f-4d5f-ae48-ded54b3440ac?utm_source=chatgpt.com "Import email, contacts, and calendar from an Outlook .pst file"
[4]: https://learn.microsoft.com/en-us/microsoft-365/admin/setup/add-domain?view=o365-worldwide&utm_source=chatgpt.com "Add a domain to Microsoft 365"
[5]: https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider?view=o365-worldwide&utm_source=chatgpt.com "Add DNS records to connect your domain"
[6]: https://www.ionos.co.uk/help/domains/connecting-a-domain-with-microsoft-365-from-a-third-party/authenticating-your-domain-for-microsoft-365-using-a-txt-record/?utm_source=chatgpt.com "Authenticating Your Domain for Microsoft 365 Using a TXT ..."
[7]: https://support.microsoft.com/en-us/office/export-emails-contacts-and-calendar-items-to-outlook-using-a-pst-file-14252b52-3075-4e9b-be4e-ff9ef1068f91?utm_source=chatgpt.com "Export emails, contacts, and calendar items to Outlook ..."