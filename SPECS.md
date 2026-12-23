# House Pals: set-up specs for the morning
## S1. The Housecall Pro check (decides the route)

Where in Housecall Pro | Look for | 

Account / billing | Plan name and price; monthly or yearly | 

Online booking settings | On or off; services and prices; service area (ZIP codes); job length; arrival windows; lead time; whether bookings need her approval | 

Employees | Cleaners listed; app access; what a cleaner can see | 

Integrations → QuickBooks Online | Available on her plan; connected or not | 

Integrations → Google Calendar | On; which Google account; one way (Housecall Pro to Google) | 

Marketing | Postcards or emails being sent (must be kept or replaced) | 

Customers, jobs | Export both, whatever the route (her records) | 

## S2. Safety and history (every route)

Cloudways: take a backup of the site before any change

Stripe: find the $185 test charge (17 Dec); refund it; delete the test appointment (booked for 28 Dec)

WordPress → Booknetic → Appointments: export all; Customers: export all

Booknetic → Settings → Notifications/Workflows: note which messages exist and to whom (why she was never told)

Booknetic → Settings → Payments: note Stripe set-up; Stripe: where payouts go (which bank account)

Prompts G and H turn the exports into the list of people to call; Vickie calls them, nobody else

## S3. Route A: switch on Housecall Pro

Setting | Set to | 

Online booking → services | Regular cleaning and move-in/move-out, by home size, with her prices (Prompt A); plus "Request an estimate" | 

Online booking → availability | From the team's schedule; real job lengths per home size; lead time (for example next day at the earliest) | 

Online booking → service area | The ZIP codes she serves (and by day, if it allows) | 

Online booking → payment | None at booking (she bills after) | 

Notifications | New booking: text and email to Vickie; confirmation to the customer from House Pals | 

Employees | Each cleaner invited to the app; sees own jobs and addresses only | 

QuickBooks Online | Connect; jobs to invoices; repeating jobs auto-invoiced | 

Google Calendar | One-way copy on, to the Google account her Claude reads | 

Website | Online booking → Share → copy the button code; it replaces the "Book online" buttons. The old Booknetic form and its Stripe: switched off after the history export (kept, not deleted) | 

Test | Book a test job at a busy time (must be refused) and a free one (must appear, phone buzzes); delete it | 

## S4. Route B: the website form on Google Calendar

Setting | Change to | Why | 

WordPress → Settings → General → Timezone; Booknetic timezone | Los Angeles | 9 AM showed as 1 AM | 

Booknetic → Google Calendar | Two-way sync with the one central Google Calendar (check the add-on is installed) | Busy times block booking; bookings land on her calendar | 

Booknetic → Customer form | Street address, city, ZIP (required); home size; pets; entry notes | No address was asked | 

Booknetic → Locations / working hours | Only the ZIP codes she chooses, by day if possible | "If I'm in San Mateo…" | 

Booknetic → Services | Real job lengths per home size; add "Request an estimate" (no payment, no time) | Every job was one hour | 

Booknetic → Payment methods | "Pay after the cleaning" (local) as the default; card optional | She bills; check or transfer | 

Booknetic → Notifications/Workflows | New booking: email and text to Vickie; confirmation from House Pals (not a Google invite) | She was never told | 

Housecall Pro | Export customers and jobs; recreate regular customers as repeating Google events (Claude drafts the list from the export; she checks); cancel when Google is running | Nothing lost | 

Test | Busy time refused; free time accepted, on Google at the right time, phone buzzes; delete | Proof | 

Booknetic 3.8.10; menu names may differ slightly. Two-way Google sync is documented for Google, not Zoho: if she prefers Zoho, check first. Route C (Jobber): same tests as S3, plus importing her customers from the Housecall Pro export; decided and done later as paid work.

## S5. Connecting her Claude

Connection | How | What Claude can do | Test | 

Google Calendar and Gmail | Claude → Settings → Connectors → Google; sign in as housepalssf@gmail.com | Read calendar and email; draft replies. Does not send or create events | "What is on my calendar next week?" | 

QuickBooks | Connectors → "Intuit QuickBooks" (the new official one; the old one leaves the directory on 22 Dec and stops in January) | Reports, invoices, customers | "Which invoices are unpaid?" | 

Stripe | Connectors → Stripe (mcp.stripe.com); choose live mode, read-only | Read payments, failures, refunds | Prompt G | 

Her files | Claude desktop app; give access to chosen folders only | Read names, dates, contents she allows | Prompt F | 

Her website | S6 | Draft and change pages, with her yes | "List the pages on my website" | 

Yahoo email | Not connectable | - | Forward to Gmail, or a House Pals address later (paid) | 

Never give Claude a password. Bank data only as downloaded statement files.

## S6. Connecting Claude to WordPress

WordPress → Users → Profile → Application Passwords → create "Claude" (revocable at any time).

Install the official WordPress MCP Adapter plugin and switch it on.

Claude → Settings → Connectors → Add custom connector → the site's MCP address (https://house-pals.com/wp-json/mcp/mcp-adapter-default-server), sign in.

Test: "List the pages on my website."

Plan B if the sign-in does not work: build the pages in the WordPress editor from Prompt B's text with her, and connect later. Untested before Wednesday.

## S7. The website build

Her colour choice from the two versions in site/; home page as normal editable WordPress blocks, section by section; photos to the media library.

"Book online" → Housecall Pro button (A) or /book-now/ (B); "Request an estimate" next to it.

Everything saved as drafts; she publishes. Old pages with wrong claims kept as drafts.

## S8. The Today board

today-board/TODAY_BOARD.html on her desktop (bookmark it); boxes as in section 6; prints on one landscape page.

She fills it each morning with Prompt E, or her Claude does from her calendar, unpaid list and notes.

Kept on her computer only. Moving it behind a login on her website is paid work.
