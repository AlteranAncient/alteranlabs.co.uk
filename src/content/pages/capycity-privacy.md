---
title: "CapyCity privacy policy"
description: "What the CapyCity apps and server keep, who can see it, and how long it is kept."
---

_Last updated 22 December 2026._

CapyCity counts how many people are in a room. A steward taps for each person who goes in or out, which records nothing about the people being counted. Organisers can also turn on badge scanning, described below.

## Who is responsible

CapyCity is software made by Alteran Labs. It is **run by each convention's organisers on their own server**, and they decide what is collected and why. The organisers are responsible for the information held on their server, and the Alteran Labs apps send it nowhere else. Alteran Labs does not receive it, has no advertising or analytics in the apps, and does not sell or share it.

Where Alteran Labs runs a server itself, for testing or review, it holds made-up data only and the same rules apply.

For questions about a convention's information, ask its organisers. For questions about the apps, write to [webmaster@alteranlabs.co.uk](mailto:webmaster@alteranlabs.co.uk).

## If you count with the app

For each phone that joins, the server keeps:

- **The name or callsign you type in.** This is the only thing you tell it about yourself.
- **Whether the phone is an iPhone or an Android phone.** Nothing more specific: not the operating system version, the model or the make.
- **The app version.**
- **The battery level**, as a percentage, so the organisers can see a phone that is about to go flat.
- **How many counts are waiting to be sent**, **when the phone last got in touch**, and **how far its clock is from the server's**, which is used to put counts in the right order.
- **Which doors you covered**, and when you made each count or headcount.
- **A scrambled form of the phone's sign-in token.** The token itself stays on your phone.

It does not collect your phone number, serial number or other hardware identifier, advertising identifier, the phone's name, contacts, photos or location.

Your phone keeps the address of the convention's server and the sign-in token that lets it count. You can remove them by signing out or deleting the app.

### Can it identify me?

Those details do not identify anyone on their own. Two things can:

- **The name you type.** If you use your real name, the organisers can see who was covering which door. Use a callsign if you would rather they did not.
- **A staff account.** If you join by signing in with an account, the phone is linked to that account.

The server also sees the network address your phone connects from, as any website does. It is not stored with your phone's record. It is used only to limit repeated sign-in attempts on the staff website, and those are deleted after a day. The organisers' hosting provider may keep ordinary connection logs.

## Badge scanning

Badge scanning is off unless a convention's organisers set it up on their server, and they should tell attendees when they do. If you were not told that badges are scanned at an event, they are not.

The organisers set it up in one of two ways:

- **Their own badge list.** They import a file of badges into their server: each badge's number and, if they include them, its card ID, the name on it, its type, whether it is valid and which days it is for. This covers everyone on the list, whether or not their badge is ever scanned. The server keeps scrambled forms of the number and card ID, and encrypts the rest.
- **Their registration system.** The server asks it about each badge as it is scanned, which records that it was asked.

When a badge is scanned, at a door or in a spot check by security staff, the person on the door is shown the badge name, badge number and badge type.

For each scan the server keeps the badge type, the door, the time, and a scrambled form of the card or badge number that cannot be read back, so that one badge is not counted in twice. It does not keep the name or the number with a scan, unless the badge has been revoked or the organisers have hotlisted it. Then they are kept, encrypted, and shown to the event's staff, as is the hotlist itself. Scans, the hotlist and any badge list are deleted 30 days after the end of the convention.

## Camera, NFC and location

- **The camera** is used only to scan a joining QR code.
- **NFC** is used only to read badges, where the organisers have set up badge scanning.
- The apps do not collect your location, contacts, photos or advertising identifier.

## Who sees it

The convention's staff accounts, and anyone watching its wallboard, which shows who is covering each event.

## How long it is kept

Names and phone details are removed 30 days after the convention ends. The counts are kept for planning, no longer linked to anyone. Backups made by the organisers may hold information for longer.

## If you have a staff account

Staff accounts hold your name, email address and sign-in details (passkeys, or the single sign-on provider you use), and a record of the changes you make, including from the app. These are not removed after a convention. Ask the organisers to delete your account.

## Security

CapyCity is not designed to hold sensitive information, such as health or financial details or identity documents. It holds little personal information, as described above. It is still protected as though it did.

**In transit.** Everything sent between the apps, the website and the server is encrypted, and nothing is served over plain http. The server accepts only TLS 1.3 with post-quantum key exchange by default, so phones and browsers that cannot do that are turned away.

A convention's system administrator may relax this where they need to. They can let older phones in using a classical (not post-quantum) key exchange, which still uses TLS 1.3. If the event's registration system cannot do TLS 1.3 with post-quantum key exchange, they can allow the server's connection to it to fall back to TLS 1.2. The server records which kinds of older connection were used, without recording who made them.

**At rest.** Sensitive details held by the server, such as sign-in provider secrets and badge lists and the details of revoked or hotlisted badges, are encrypted by the server before they are stored. Backups are always encrypted. Beyond that, how the rest of the stored data is protected, such as disk encryption, depends on where the organisers host the server.

## Changes

If this policy changes, the new version is posted here with a new date.
