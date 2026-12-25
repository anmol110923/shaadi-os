# Shaadi OS

A planner for Indian weddings: functions (haldi to reception), guest list with RSVPs, vendors and instalments, budget, and personal WhatsApp invites. One static HTML file, no build step, no backend.

## Run it

    npx serve .

Then open the link it prints.

## Where the data lives

Everything is saved in your browser's `localStorage`, under the key `shaadiOS.v1`. Nothing is uploaded, and there is no login.

- Data does not sync. Another phone, another browser or another site address starts empty.
- Clearing browser data deletes the plan. Take a backup regularly: **Backup download karo**, on every planner tab and in settings (gear icon).
- To move devices, download the backup on the old one and use **Backup se wapas lao** on the new one. Restoring replaces what is in that browser.
- The backup file contains names and phone numbers. Don't commit it to this repo.

## Invites and RSVP

Each guest's invite is packed into the link itself (the part after `#`), so it opens on any phone without a backend. It holds the couple's names, the guest's name and head count, the host's WhatsApp number, and that guest's functions. Anyone with the link can read those details, but not the guest list or the budget.

The guest's reply comes back as a WhatsApp message. It does not update the planner: tap the function chip next to the guest to mark yes or no.

Links use the site address you are on when you send them, so send invites from the live site, not from localhost or a preview deployment. You can set a different address in settings.

## Deploy

GitHub Pages, served from the root of `main` (Settings > Pages > Deploy from a branch). There is no build step, and every push to `main` redeploys.

Live: https://anmol110923.github.io/shaadi-os/
