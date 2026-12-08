# Website stack check

Shows which platform each of a company's websites runs on. If the main site, the
campaign sites and the brand sites run on different systems, the company has
**disconnected website infrastructure**: every site needs its own skills, its own
developers and its own way of publishing.

Python 3.9+, standard library only. Built with AI help (Claude).

## How it works, in plain words

1. **Find the sites.** Every website with a padlock (https) has a security certificate,
   and certificates are logged publicly. The script looks up every subdomain of the
   company in that log (crt.sh), for example `shop.company.com` or `events.company.com`.
   Brand sites on other domains (`brand.com`) you add by hand.
2. **Open each site.** It downloads each homepage, like a browser would.
3. **Read the fingerprints.** Every platform leaves traces in the page code. WordPress
   pages load files from `/wp-content/`, Adobe AEM from `/content/dam/`, Next.js from
   `/_next/`. The script checks for about 25 of these.
4. **Leave out what isn't a website.** Job boards, help centres and documentation tools
   are recognised but don't count, and neither do sites that send you to another
   company's domain (a donation or booking provider).
5. **Give a verdict.** Two or more different platforms means disconnected.

## Run

```bash
python3 website_stack.py company.com                      # main domain plus its subdomains
python3 website_stack.py company.com brand-a.com brand-b.nl  # add brand sites on other domains
python3 website_stack.py company.com --no-scan             # only the sites you name
python3 website_stack.py --selftest
```

## Example output (real run)

```
site,platform,counts,all_fingerprints
www.framer.com,Framer,yes,Framer
www.framer.dev,other company's site (Framer),no,Framer

Single platform: Framer
```

| column | meaning |
|---|---|
| `platform` | The content system if one is found, else the framework (Next.js, Nuxt), else the tool |
| `counts` | `yes` if it is one of the company's own websites |
| `all_fingerprints` | Everything found on the page, to double-check by eye |

## Limits

- It reads the homepage only. A site can mix platforms on deeper pages.
- `unknown` means no fingerprint was found, not that there is no platform.
- crt.sh is sometimes busy. The verdict then says the subdomain scan failed; run it again later.
- A custom build on Next.js can sit on top of the same content system as the main site.
  Treat the verdict as a lead to check, not a fact.
