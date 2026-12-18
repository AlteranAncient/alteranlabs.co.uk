---
title: "CapyCity privacy policy"
description: "What the CapyCity apps and server keep, who can see it, and how long it is kept."
---

_Last updated 18 December 2026._

CapyCity counts how many people are in a room. The standard app is a touch-to-count clicker: a steward taps for each person who goes in or out. It records nothing about the people being counted.

## Who is responsible

CapyCity is software made by Alteran Labs. It is **run by each convention's organisers on their own server**, and they decide what is collected and why. The organisers are responsible for the information held on their server, and the Alteran Labs apps send it nowhere else. Alteran Labs does not receive it, has no advertising or analytics in the apps, and does not sell or share it.

Where Alteran Labs runs a server itself, for testing or review, it holds made-up data only and the same rules apply.

For questions about a convention's information, ask its organisers. For questions about the apps, write to [webmaster@alteranlabs.co.uk](mailto:webmaster@alteranlabs.co.uk).

## If you count with the app

The server keeps:

- the name or callsign you enter
- whether your phone is an iPhone or Android, the app version, battery level, how many counts are waiting to be sent, and when it was last in contact
- which doors you covered, and when you made each count or headcount

Your phone keeps the address of the convention's server and a sign-in token that lets it count. You can remove them by signing out or deleting the app.

## Badge scanning

**The standard CapyCity app does not scan badges.** It does not use NFC and cannot read a badge or card.

Badge scanning exists only in special builds of the app made for specific events. It needs a custom connection to that event's own registration system, so it is switched on only where the organisers have arranged this with Alteran Labs and have told their attendees. If you were not told that badges are scanned at an event, they are not.

Where it is used, at a door or in a spot check by security staff, CapyCity asks the event's registration system whether the badge is good. That records that it was asked, and shows the person on the door your badge name, badge number and badge type.

It keeps the badge type, the door, the time, and a scrambled form of your card or badge number that cannot be read back, so that one badge is not counted in twice. It does not keep your name or the number itself, unless your badge has been revoked or the organisers have hotlisted it. Then they are kept, encrypted, and shown to the event's staff, as is the hotlist itself. These records are deleted 30 days after the end of the convention.

Future versions may let organisers load a prepared list of badge identifiers with simple validity rules, instead of connecting to a registration system. The same limits would apply, and this policy would be updated first.

## Camera, NFC and location

- **The camera** is used only to scan a joining QR code.
- **NFC** is used only in the special badge-scanning builds above, only to read badges. The standard app does not use it.
- The apps do not collect your location, contacts, photos or advertising identifier.

## Who sees it

The convention's staff accounts, and anyone watching its wallboard, which shows who is covering each event.

## How long it is kept

Names and phone details are removed 30 days after the convention ends. The counts are kept for planning, no longer linked to anyone. Backups made by the organisers may hold information for longer.

## If you have a staff account

Staff accounts hold your name, email address and sign-in details (passkeys, or the single sign-on provider you use), and a record of the changes you make, including from the app. These are not removed after a convention. Ask the organisers to delete your account.

## Security

Everything sent between the apps and the server uses TLS 1.3 with post-quantum key exchange, and sensitive details on the server are encrypted.

## Changes

If this policy changes, the new version is posted here with a new date.
