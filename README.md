# MJ Properties project handoff

This folder holds everything built so far for MJ Properties (owner: Aquib, Bashundhara R/A, Dhaka). Give this README to the new Claude account so it can continue the work.

## Owner preferences
- No emojis in any reply or message.
- No hyphens or dashes used as punctuation in messages or posts.
- Aquib is new to GitHub and Supabase. Give short numbered steps and say exactly where to click.
- Guest messages are in English and Bangla. Guests choose the language on the form.

## What exists

1. **MJ Booking app** (folder github-MJ-Bookings). Hosted on GitHub Pages.
   - index.html is the guest page. It only works with a private link ending in ?t=CODE. It shows the booking and price, a policy summary, a full policy, and a form with a required ID upload (NID or passport). Couples must also upload a marriage certificate. After the guest submits, the same link shows "details received", and once staff confirm it shows the confirmed summary (address, dates, times, map, caretaker phone, total, paid, balance).
   - staff.html is the staff page. Staff log in with email and password. Tabs: Bookings, New booking, Rates. A booking page shows guest details, ID photo buttons (signed links valid 5 minutes), editable price, cleaning fee and deposit, payments (bkash, nagad, cash, bank_transfer, airbnb), Confirm, Cancel, WhatsApp summary, and delete ID files or booking. It warns about overlapping dates. At Atiq Palace the Whole Duplex clashes with Level 6 and Level 7.
   - manifest.json, staff-manifest.json and the icon files make the apps installable on a phone home screen.
2. **MJ Properties Location app** (github-MJ-Properties-Location): search houses, copy or send address, map link, caretaker contact and bKash number on WhatsApp. Staff only.
3. **MJ WiFi app** (github-MJ-WiFi): search a flat, copy or send network name and password on WhatsApp, or show a QR code. Staff only.
4. **database** folder: SQL for Supabase. Run 00_main_setup.sql once on a new project, then 01, 02, 03_guest_names_and_level3.sql and 04_wifi_and_settings.sql.
5. **logos**: MJ Booking logo (logo.png, logo.svg). Green and gold house with MJ.
6. **policies**: the Code of Conduct, Rental Agreement and Guest Acknowledgment Form (Word files).

Note: the files in github-MJ-Properties-Location and github-MJ-WiFi are the versions Claude generated. The live GitHub versions may have small extras (for example home screen settings).

## Live addresses (GitHub organization MJ-Properties-Bangladesh)
- Staff app (one app: Bookings, New booking, Rates, Locations, WiFi): https://mj-properties-bangladesh.github.io
- Guest page: https://mj-properties-bangladesh.github.io/book.html (needs ?t=CODE)
- Repository: MJ-Properties-Bangladesh.github.io (public, GitHub Pages from main branch, root folder)
- The old personal GitHub pages still work until turned off. Delete the old Location and WiFi repositories, they contain passwords.

## Supabase
- Project URL: https://mcvjbnodoktqziskefaz.supabase.co
- Publishable key (safe in the page code): sb_publishable_Z-_bPrbE_hruBqwY4SdiZg_7HgwjAWQ
- Never share a secret key (sb_secret_) or service_role key.
- Settings used: Data API on, automatic exposure of new tables off, public sign ups off. Staff accounts are created by hand in Authentication, Users, with Auto confirm user ticked (the invite email does not work for this app).
- Staff emails: aquibmhaque96@gmail.com, mascot@gmail.com, takther@gmail.com (also listed in table public.staff).
- Tables: staff, units, bookings, payments. Storage bucket: ids (private). Guests reach data only through the functions guest_get_booking, guest_submit and token_ok. Staff access is controlled by row level security and is_staff().
- Moving to a new Supabase project means new URL and key. Replace them in index.html and staff.html (search for SB= and KEY=).

## Business rules decided
- Check in 1:00 PM, check out 10:30 AM. Check out after 10:30 AM depends on vacancy and may cost extra. Early check in costs BDT 1,000 with approval.
- Cancellation and refund rules apply only to Airbnb and direct booking guests, so they are not in the form. Early termination without refund for rule violations is kept.
- Guests see the nightly price, total rent and any deposit on the form, and total, paid and balance in the confirmed summary.
- Cleaning fee is usually included in rent. It is left empty and only charged when the house is very dirty. Security deposit also starts empty.
- A payment whose note starts with the word Deposit counts as a deposit, not as rent.
- Rule highlights: quiet hours 11 PM to 8 AM, valid ID for every adult, married couples and family units only, smoking allowed indoors with damage charged to the deposit, pets welcome.
- ID photos should be deleted after check out (button on the booking page).

## Buildings and units
House 108 J Block (Level 1, 2A, 2B, Level 4, 5A, 5B, Level 6, 8A, 8B, Rooftop; Level 3 and 7 belong to other hosts), Drik House C Block Level 8, Girls Hostel House 443 D Block (2A, 2B, 3A, 3B, female university students only, managed by Aquib's mother), House 634 G Block (Level 3, 4, 6), Atiq Palace House 643 (Level 6, Level 7, or Whole Duplex), House 653 (Noor 4 to 7), I Block 282-283 Apt 7A (managed by Aquib's mother), Baridhara Apt 5A, Mollika RUAP Uttara (1201, 1204, 1205), Saadi House 359 Level 2, Whitewood House (whole duplex only). Full details are in database/00_main_setup.sql.

## Still to do
1. Separate form for the Girls Hostel (female university students, student ID).
2. WiFi details inside the confirmed guest summary (some flats are missing WiFi entries; the Excel list was not included here because it has router logins).
3. Contact for the Girls Hostel and I Block flat is empty on purpose.
4. Optional: Bangla staff screen, change password screen, calendar view of bookings, custom domain.
5. Run 02_update_guest_summary.sql if it was not run yet.

## Security reminders
- The apps are public web pages. Guest data is protected by Supabase login and security rules, not by hiding the address.
- The WiFi app and Location app files contain passwords and phone numbers. Keep those repositories out of public sharing if possible, and do not send those links to customers.
- Keep phone screen locks on. Log out of a lost phone.

## Changes in this version
- Staff set adults and children when creating a booking. The guest form shows one block per person, each adult uploads an ID, children need a name. Guests can add visitors.
- Guest confirmed page has an invoice on the MJ Properties letterhead with Save as PDF.
- WiFi and bKash number live in Supabase tables wifi and settings, readable by staff only. House 108 Level 3 added.
- To edit WiFi entries for now, use Supabase, Table Editor, wifi.
