# NordPass vs Bitwarden: Which Is Cheaper, Is the Free Plan Enough, and Does XChaCha20 Really Beat AES-256? (Full Plan and Renewal Price Table)

Take Bitwarden if you need a free vault that stays signed in on your phone and laptop at the same time. Take NordPass if you plan to pay and want the more polished app with email masking and breach scanning built in. The price gap is the quickest way to see the split: Bitwarden Premium is $19.80 a year, while NordPass Premium costs $1.99 a month for the first year and renews at $35.88 a year.

Below are all six NordPass plans with the prices that could be verified and the dates each was checked, the real two-year cost of the paid tiers, what the free plan's "one device" limit actually means, and where the price advantage flips once you are buying for a team.

> **Quick verdict**
> - Free plan across several devices, or self-hosting: Bitwarden.
> - Paid, one person, want the cleaner interface plus built-in alias and breach tools: NordPass Premium, $1.99/mo in year one, $35.88/yr on renewal.
> - 10-person team watching costs: NordPass Teams at $19.90/mo for the 10-seat pack, against $40/mo for Bitwarden Teams.
> - 👉 [See NordPass's current plans and first-year pricing](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## NordPass plans and prices

Personal prices below were checked on 24 September 2026 and business prices on 23 October 2026. NordPass loads its plan prices dynamically, so the figures can change between checks; the Family line carries a separate note.

| Plan | Who it suits | What you get | Price and billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | One person testing the app | Unlimited passwords, sync across installs, one active session at a time | $0 | [Start free](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Premium** | A single user who wants everything | Adds concurrent sessions, Email Masking, Data Breach Scanner, Password Health, 3GB attachments, emergency access, authenticator | $1.99/mo for year one, renews at $35.88/yr, 1-year plan, excl. VAT | [Get Premium](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Family** | Up to six people | Six Premium accounts, each with a private vault | $71.88/yr list, discounted to $44.28 in year one (figure from a 19 Oct 2026 review; the plan page's dynamic pricing could not be confirmed directly) | [Get Family](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Teams** | Small teams, sold as a 10-seat pack | Admin panel, policies, activity log, Google Workspace SSO, item and folder sharing, time-limited sharing | $1.99/user/mo; 10-seat pack totals $19.90/mo, billed yearly | [Get Teams](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Business** | 5+ users needing structure | Adds shared folders, groups, breach scan for one domain, Vanta integration | $3.99/user/mo, 5-user minimum, billed yearly | [Get Business](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Enterprise** | Organisations with an identity provider | Adds Entra ID, ADFS and Okta SSO, provisioning, Network Allowlist, Activity Log API, SIEM feeds | $5.99/user/mo, billed yearly | [Get Enterprise](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |

Two things about this table are worth flagging before you compare it with Bitwarden's. The Premium discount is a first-term promotion, not the running rate, and the Family number comes from a third-party review rather than a confirmed checkout page. If you are buying Family, read the total charged for the term at checkout before you commit.

## The free plan difference is one active session, not one device

Most comparisons, including several published ones, describe NordPass Free as a one-device plan. That phrasing causes people to skip it for the wrong reason. NordPass Free stores and syncs your vault, and you can install the apps and browser extensions on as many devices as you like. The restriction is that only one session can be active at a time. Sign in on your phone while your laptop is open and the laptop session may get signed out.

That still makes it awkward for daily phone-plus-laptop use, but it is a session limit, not a device count. Paying for Premium removes the limit.

Bitwarden's free plan has no such restriction. Unlimited passwords, unlimited simultaneous devices, autofill on every platform, plus Bitwarden Send and username breach reports. A free organisation also lets two people share vault items, which covers the common case of a couple or two colleagues passing logins back and forth without pasting passwords into a chat.

A July 2025 ZDNET comparison reached the same conclusion, calling Bitwarden the better free manager for most people and noting NordPass Free's single-session rule as the practical drawback. Nothing in the pricing since then changes that for the $0 tier.

If free multi-device access is your whole requirement, Bitwarden already covers it and there is no reason to pay either vendor.

👉 [Compare NordPass Free and Premium side by side](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## What two years actually cost

Monthly equivalents hide the renewal. Here are the annual amounts, pre-tax, using the verified figures:

| Plan | Year 1 | Year 2 | Two-year total |
| --- | --- | --- | --- |
| Bitwarden Premium | $19.80 | $19.80 | $39.60 |
| NordPass Premium | $23.88 ($1.99 × 12) | $35.88 | $59.76 |

Bitwarden charges the same rate regardless of how long you subscribe. NordPass discounts the first term and then returns to list price, so the second year costs 50% more than the first. Anyone comparing "$1.99 vs $1.65" per month is comparing a promotion against a standing price.

Stretch it to three years and the gap widens: Bitwarden $59.40, NordPass $95.64. That is the number to hold in your head if you intend to keep the subscription rather than trial it.

For households, Bitwarden Families is $47.88 a year for six accounts, also flat. NordPass Family lists at $71.88 with a first-year discount, and the renewal returns to the list price. On a six-person plan the difference is bigger in absolute terms than on the single-user plan.

👉 [Start NordPass Premium at the first-year rate](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## XChaCha20 vs AES-256: what the cipher choice changes

NordPass encrypts with XChaCha20-Poly1305 and derives the master key with Argon2id, inside a zero-knowledge architecture. Bitwarden uses AES-CBC-256 with HMAC, and lets you pick PBKDF2 at 600,000 iterations or Argon2id for key derivation.

XChaCha20 is the newer algorithm and runs slightly faster on processors without AES hardware acceleration, which is common on low-end Android phones. That is a real, if small, performance point. For the threats a password manager actually faces, it does not make NordPass meaningfully safer than AES-256, which has decades of independent cryptanalysis behind it and hardware acceleration on most devices sold in the last decade. Both ciphers are considered sound.

The difference that survives scrutiny is how you verify the vendor's claims. Bitwarden's client and server code is open source, so outside researchers can read the implementation, and the company publishes audits. NordPass is closed source; you rely on Nord's internal security team plus third-party validation. NordPass holds ISO 27001 and SOC 2 Type 2, and has commissioned Cure53 assessments. Bitwarden holds SOC 2 Type II, SOC 3 and ISO 27001, plus HIPAA audits.

Both have been independently audited and neither has suffered a public breach of user vaults, so this is not a case of one product being unsafe. It is a question of whether you want to check the code yourself or accept an auditor's report.

If your master password is weak or reused, or you skip multi-factor authentication, neither cipher rescues you. Set up MFA and store recovery codes somewhere outside the vault.

## Sharing, handoffs, and self-hosting

Inside a team, NordPass shares items and folders, and paid plans can make a share time-limited, from one hour up to one month. Bitwarden uses organisations and collections, with access controlled per collection.

Sharing with someone who has no account is where the two diverge most. NordPass added link sharing in release 7.12: an admin has to enable it for the organisation, it is off by default, and it works on business and personal plans. NordPass's own sharing documentation does not spell out expiry options for those external links. Bitwarden Send handles text or files with an expiry of up to 31 days, an optional password, and a maximum view count.

If you regularly hand credentials to a client or contractor, the Bitwarden Send controls are more granular. Practical habits matter either way: send the link and the passcode through different channels, pick the shortest expiry that works, and never open a one-view link just to test it, because your test is the view.

Bitwarden also offers official self-hosting through Bitwarden Unified, deployed with Docker, and a well-known community fork, Vaultwarden. NordPass does not offer self-hosting at all. For anyone who needs the vault on their own infrastructure, that ends the comparison.

## Teams and family: where the price flips

Ten users on annual billing: NordPass Teams is $19.90 a month for the 10-seat pack, Bitwarden Teams is $40 a month. NordPass is about $20 a month cheaper, roughly $241 a year, which is the one scenario where the cheaper product is the one with the marketing budget.

SSO changes the math. Google Workspace SSO is included from NordPass Teams upward. Entra ID, ADFS and Okta SSO, plus automatic provisioning, require NordPass Enterprise at $5.99 per user per month. Bitwarden puts SAML and OIDC SSO in Enterprise at $6 per user per month, and adds SCIM plus a Directory Connector for LDAP and Active Directory.

At ten users needing full SSO, that is $59.90 a month against $60. The two converge, so decide on administration, directory sync and whether you want the option to self-host later.

For families, Bitwarden Families gives six accounts with shared collections for $47.88 a year at a fixed rate. NordPass Family gives six Premium accounts and lists at $71.88 a year after any first-year discount. If you are setting this up for relatives who have never used a password manager, NordPass's guided setup is the easier introduction; several reviews, including Cybernews in September 2026, single out its interface as the friendliest for beginners.

## Who should not buy NordPass

Three groups are better served elsewhere, and it is worth being blunt about it.

You need a free vault open on multiple devices at once. Bitwarden's free plan does this; NordPass's does not.

You want to self-host or audit the source code. Only Bitwarden offers either.

You are a solo user optimising purely on annual cost. Bitwarden Premium is $19.80 a year against NordPass's $35.88 renewal, and the extra $16 covers a modest feature set, not a different class of security.

NordPass earns its place for people who will pay for a smoother product: a cleaner interface, Email Masking for signups, a Data Breach Scanner that watches email addresses and card details, and one account shared with NordVPN, NordLocker and NordProtect if you already use them. Bundle pricing varies by offer, so check the total rather than assuming the package is cheaper.

## Before you switch managers

Password exports are less complete than people expect. Shared items, file attachments, authenticator seeds and passkeys often do not travel in the CSV. NordPass states plainly that its passkeys cannot be imported or exported to other managers, so every site using a NordPass passkey needs a new one created in the destination vault. Set up two-factor codes again in the new authenticator before you lose access to the old one, and delete the export file once the import is done.

Whichever direction you move, confirm the new vault works, including on an account with MFA enabled, before you close or cancel the old one.

## FAQ

**Is NordPass safer than Bitwarden?**
Both use zero-knowledge architecture and strong encryption, and both have been independently audited with no significant breach history. Bitwarden's open code can be inspected by anyone; NordPass relies on ISO 27001, SOC 2 Type 2 and Cure53 assessments. For a normal threat model, neither choice changes your risk much.

**Is NordPass free really limited to one device?**
It is limited to one active session. You can install it on as many devices as you want and your data syncs, but signing in on a second device may sign you out of the first. Premium removes the limit.

**Which one is cheaper after the first year?**
Bitwarden. Premium stays at $19.80 a year; NordPass Premium goes to $35.88 a year. Two years of Bitwarden Premium costs $39.60 against $59.76 for NordPass.

**Can Bitwarden be self-hosted?**
Yes, through Bitwarden Unified in Docker, or the community Vaultwarden project. NordPass does not offer self-hosting.

**Can I get a refund from NordPass?**
Personal plans bought directly carry a 30-day money-back guarantee, confirmed in NordPass's help centre and updated 14 September 2026. It applies to the initial purchase only, so a renewal charge is not covered. Cancelling auto-renewal and requesting a refund are separate steps; you have to contact support.

## The decision, in one pass

Free vault on phone and laptop together: Bitwarden. Self-hosting or code you can read: Bitwarden. Lowest cost as a single paying user: Bitwarden at $19.80 a year, flat.

Polished app, email aliases and breach monitoring in one place, and you accept $35.88 a year from year two: NordPass Premium. Ten-person team without SSO requirements: NordPass Teams at $19.90 a month. Ten-person team needing full SSO: either, at roughly $60 a month.

Before you enter card details, look at the checkout total for the full term and the renewal price listed there, not the monthly headline. NordPass's plan page loads its prices dynamically, so the figure you see is the one that counts.

👉 [Check the current NordPass price and renewal terms at checkout](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
