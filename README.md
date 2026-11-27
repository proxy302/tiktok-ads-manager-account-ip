# Which IP should I use for TikTok Ads Manager? One per person in Business Center, none per ad account (2026)

**TikTok Ads Manager is used through each person's own TikTok for Business login, and ad accounts are handed to that person in Business Center with a role (Admin, Operator or Analyst). The IP therefore belongs to the person, not to the ad account. If the people running your campaigns work from a stable office or home line, you need no special IP. If someone works from shared or changing networks (coworking spaces, hotels, a public VPN exit, a home line that changes address), give that person one static ISP IP in the country where they work and keep it while they run the accounts.** An agency of six buyers handling eighty client ad accounts needs six IPs at most. Proxy302 maintains this repository and sells these proxies. A static ISP IP costs $7.99 for 30 days, or $0.50 for a one-day test, the same in every country. Static IPs of 30 days or longer are dedicated to the buyer. An IP gives a legitimate advertiser a consistent connection; it does not change TikTok's advertising policies, reverse a suspension or replace any verification TikTok asks for.

> Proxy302 maintains this repository and sells the IPs described here; we are a vendor, not a neutral reviewer. 中文：[README.zh-CN.md](README.zh-CN.md)

## Contents

1. [How access works in TikTok for Business](#1-how-access-works-in-tiktok-for-business)
2. [When a fixed IP is worth it](#2-when-a-fixed-ip-is-worth-it)
3. [Counting IPs](#3-counting-ips)
4. [Which kind of IP](#4-which-kind-of-ip)
5. [Setup](#5-setup)
6. [If an ad account is suspended](#6-if-an-ad-account-is-suspended)
7. [Troubleshooting](#7-troubleshooting)
8. [FAQ](#8-faq)
9. [Related](#9-related)

## 1. How access works in TikTok for Business

Business Center is where a company keeps its ad accounts, TikTok accounts and other assets, and where people get access to them. From TikTok's Business Help Center:

| Level | Roles | What they can do |
|---|---|---|
| Business Center | **Admin**, **Standard** | Admins have full access to the Business Center; Standard members work on the accounts and assets assigned to them ([roles](https://ads.tiktok.com/help/article/about-business-center-roles-and-permissions)) |
| Business Center, finance | **Finance Analyst**, **Finance Manager** (added on top of a basic role) | View finance records, or also manage balances, billing groups and invoices |
| Ad account | **Admin**, **Operator**, **Analyst** | Admin manages settings, finances and permissions; Operator creates and edits campaigns and sees performance; Analyst views ads and performance data ([asset permissions](https://ads.tiktok.com/help/article/about-assets-and-asset-level-permissions)) |

A colleague is added under **Users**, **Add Members**, with their email address and a role; one Business Center can have up to 4,000 members ([how to add members](https://ads.tiktok.com/help/article/add-users-tiktok-business-center)). An agency working on a client's ad account asks for access under **Accounts**, **Advertiser accounts**, **Add advertiser account**, **Request Access**, entering the ad account ID, and the account's owner approves ([request access](https://ads.tiktok.com/help/article/request-access-to-ad-accounts-in-business-center)).

So nobody needs anyone else's password, and no ad account has a login of its own that could need its own IP.

## 2. When a fixed IP is worth it

| Situation | Fixed IP? |
|---|---|
| Everyone works from the company office | No |
| Staff work from home on broadband that keeps one address | No |
| Staff work from coworking spaces, hotels or client sites | Yes, one per person |
| Home broadband that changes its public address every few days | Yes, for that person |
| A corporate VPN that exits in another country, or in a different place each day | Yes: one address in the country where the person works |
| You want extra TikTok for Business logins for one person | No IP makes that a good idea; add the person once and give them the roles they need |

## 3. Counting IPs

| Team | Ad accounts | IPs |
|---|---|---|
| Brand with 2 marketers in one office | 3 | 0 |
| Brand with 2 marketers, both remote on changing lines | 3 | 2 |
| Agency, 6 buyers, mostly coworking | 80 client accounts | up to 6 |
| Solo freelancer, 4 clients, stable home line | 4 | 0 |

The rule is simple: one IP per person who needs one, and zero per ad account, TikTok account or Business Center.

## 4. Which kind of IP

| Option | Same address every day? | For working in Ads Manager |
|---|---|---|
| Public VPN exit | No, and crowded | Poor fit |
| Rotating residential proxy | No, by design | Poor fit for signed-in work; fine for viewing public pages logged out |
| Datacenter IP | Yes | Works, but it is plainly a server network |
| Static ISP IP | Yes, for the whole term | Good fit |

Proxy302's static ISP IPs are priced per IP and the same in every country: 1 day $0.50, 30 days $7.99, 60 days $15.98, 90 days $23.97. Each IP is HTTP or SOCKS5, chosen when you buy.

Black Friday, 24 Nov to 4 Dec 2026 (UTC+8): static ISP 60 days $14.00 and 90 days $18.00; 1 to 30 days unchanged. <!-- bf2026 -->

See [proxy302.com/locations](https://proxy302.com/locations/) for the countries and [proxy302.com/pricing](https://proxy302.com/pricing/) for all prices. Choose the country the person works in. The markets your campaigns target are set in the campaign, not by your IP.

## 5. Setup

1. **One IP per person who needs one.** Pick HTTP for browser use; Chromium browsers cannot authenticate to a SOCKS5 proxy with a username and password.
2. **Confirm the exit** before anything else (USER, PASS, HOST and PORT are placeholders):

   ```bash
   curl -sS -x "http://USER:PASS@HOST:PORT" https://ipinfo.io/json
   ```

   Look for the country you bought and an internet provider in `org`.
3. **Make one browser profile for TikTok for Business** and set the proxy there. `https://ipinfo.io/json` opened in that profile should show the same result.
4. **Sign in with your own login** and open Business Center and Ads Manager only from that profile on your computer.
5. **Ask an Admin to add you** to the Business Center and assign the ad accounts you work on, as Operator or Analyst unless you really need Admin.
6. **Turn on two-step verification** for your login if it is not already on.
7. **Keep the IP running**: renew before the term ends or turn on auto-renew. Renewal keeps the same address; an expired IP is released and a new order gets a new address.

## 6. If an ad account is suspended

An IP has nothing to do with the outcome. TikTok's own steps ([troubleshooting a suspended ad account](https://ads.tiktok.com/help/article/how-to-troubleshoot-a-suspended-ad-account-on-tiktok), last updated April 2025):

- Appeal from inside the suspended account: **? Help**, **Submit ticket**, **Account/Ad Review**, **Account Review**, **Account Suspension Appeal**.
- Appeals must be sent within 180 days of the suspension, and TikTok says a reply should come within two business days.
- TikTok asks you to avoid creating any new ad accounts while the appeal is being reviewed.

Moving to a different IP, a different browser or a new Business Center does not change any of this.

## 7. Troubleshooting

| What you see | Likely reason | What to do |
|---|---|---|
| Repeated login verification | Signing in with and without the proxy, or from two browsers | Keep TikTok for Business in one profile |
| A buyer's session appears on another buyer's IP | A browser profile was cloned with its proxy settings | One profile, one IP, one person; check each exit |
| Ads Manager will not load one morning | The IP's term ended | Renew earlier or switch on auto-renew |
| `407 Proxy Authentication Required` | Wrong proxy credentials in the browser | Copy them again from the console |
| Blank pages in Chrome with a SOCKS5 IP | Chrome cannot log in to SOCKS5 | Use an HTTP IP for the browser |

## 8. FAQ

**Do I need a separate IP for each ad account?**
No. Ad accounts are assets in Business Center. One person with one login reaches all the accounts they are assigned.

**Should the IP be in the country my ads target?**
No. Targeting is a campaign setting. The IP should be where the person signing in works.

**TikTok asked us to verify the business. Can a proxy help?**
No. Complete the verification with your real company details. A proxy is not part of it.

**Can two buyers share one IP?**
Keep one person per IP, so each person's sessions stay theirs.

**Does the IP also need to cover the TikTok app on my phone?**
No. The TikTok app on your own phone can stay on the phone's own connection. The fixed IP is for the browser where you work in Business Center and Ads Manager.

**Is there a free trial?**
No. The cheapest test is one static ISP IP for one day at $0.50.

## 9. Related

- [TikTok Shop seller IP for the US and UK](https://github.com/proxy302/tiktok-shop-seller-ip-us-uk)
- [How do I set up a static residential IP for TikTok?](https://github.com/proxy302/proxy-guides/blob/main/static-residential-ip-for-tiktok/README.md)
- [How do I open one Chrome window with its own proxy?](https://github.com/proxy302/proxy-guides/blob/main/chrome-proxy-one-window/README.md)
- [Facebook ad account IP](https://github.com/proxy302/facebook-ads-account-ip) · [YouTube channel team IP](https://github.com/proxy302/youtube-channel-manager-ip)

*Facts checked 27 November 2026.*
