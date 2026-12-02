# OSINT Case Study: Mapping an Influencer-Driven Internship & Scholarship Traffic Funnel (`mego9.net` & `darketer.com`)

**Author:** Abdelrahman Tarek Eldeeb  
**Date:** December 2, 2026  
**Methodology:** Passive Open-Source Intelligence (OSINT), Infrastructure & Ad-Tech Pivoting, Web Archiving, Multi-Platform Funnel Analysis, and Digital Image Forensics  

---

## 1. Executive Summary

This investigation examines **`mego9.net`**, an Arabic/English WordPress portal that leverages social media influencer funnels and institutional branding—such as the *Central Bank of Egypt Summer Internship 2026* and *Harvard University Free Courses*—to capture user traffic, monetize pageviews via ad-tech networks, and harvest subscriber emails. Direct verification against the official Central Bank of Egypt portal (`cbe.org.eg`) confirmed that no corresponding summer internship program was listed, substantiating the deceptive clickbait nature of the promotional hook.

Through passive reconnaissance, historical DNS/archive correlation, `ads.txt` verification, BuiltWith tracker logs, image metadata forensics, and cross-platform pivoting, this report reconstructs `mego9.net`’s multi-stage evolution from a viral app blog (2024) and multilingual gambling SEO spam hub (late 2025) into an AI-assisted career and scholarship portal (2026). Expanding the investigation across YouTube, TikTok (~750K followers), Telegram (`@DalyJobs`), and `lilnk.to` shortlinks uncovered a multi-domain traffic-arbitrage network connecting **`Daly AbdElNaby`** channels to **`darketer.com`**, where standardized article footers explicitly designate `facebook.com/DalyAbdElNaby` as the site's official support team.

---

## 2. Investigation Scope & Ethical Boundaries

* **Strict Passive Collection:** All intelligence was gathered exclusively from publicly accessible web resources, passive DNS/certificate repositories, public web archives, `urlscan.io`, `Web-Check`, and client-side HTTP responses. No active vulnerability exploitation, brute-forcing, or unauthorized access attempts were performed.
* **Privacy & Minimization:** Non-public contributor names identified in WordPress sitemaps have been partially redacted (`A******* E******`) to avoid unnecessary exposure of freelance writers, while public-facing creator channels directly embedded in the traffic and monetization loop are documented objectively.

---

## 3. Distribution Vector & Multi-Node Traffic Funnel

1. **Social Media Promotional Hook (Facebook):** Egyptian career content creator **Michel Elmasry** published promotional posts targeting students and job seekers with high-demand opportunities (such as *Central Bank of Egypt Summer Internship 2026*), directing users to the comments section rather than embedding external links in the main post body.
2. **Bridge Page (`heylink.me`):** Placement of a link-in-bio aggregator URL in the comments acting as an intermediary buffer between the social platform and the destination domain.
3. **UTM-Tagged Landing Page & Official Source Verification:** Redirection to `https://mego9.net/en/central-bank-of-egypt-summer-internship-2026/?utm_medium=social&utm_source=heylink.me`. Cross-checking the official Central Bank of Egypt website (`cbe.org.eg`) confirmed the absence of any active summer internship announcement matching the article's claims.
4. **Outbound Interstitial (`lnkd.in`):** Call-to-action buttons inside the article routing users to a shortened LinkedIn interstitial link (`https://lnkd.in/dxsfNNGh`) after ad impressions and email capture prompts are served.
5. **YouTube Creator Attribution (`@Dalyjob`):** Backend telemetry on `mego9.net`—specifically WordPress author records (`daly-abdelnaby`, display name `Dr, Daly AbdElNaby`) and embedded YouTube videos (`dMR7l0Cf5wc`, `coLaa2m4G5g`)—linked directly to the public YouTube channel **`Daly AbdElNaby - وزير الشغل`** (`https://www.youtube.com/@Dalyjob`). Created on **January 28, 2025**, the channel published **1,164 videos** (252,617+ views) using career/scholarship hooks, omits a public business email address, and routes viewers via `https://lilnk.to/ldAkQ` under *"Apply on the Website"*.
6. **High-Volume TikTok Amplification Node (~750K Followers):** Cross-platform pivoting from `@Dalyjob` identified an associated TikTok account with approximately **750,000 followers** acting as the primary top-of-funnel traffic engine while showing a strong view-to-engagement disparity.
7. **Telegram Traffic Router (`t.me/s/DalyJobs`):** Search dorking surfaced **`Daly AbdElNaby Jobs`** (`@DalyJobs`, ~9.54K subscribers with a `550K` profile badge graphic, 210 links, and 1.02K–1.28K views per post), distributing scholarship and free-course hooks through `lilnk.to` shortlinks (`lilnk.to/xDKFo`, `lilnk.to/QDXNI`, `lilnk.to/SAnUG`), including links resolving toward `darketer.com`.

---

## 4. Historical Domain Lifecycle (`mego9.net` Wayback Analysis)

| Phase | Timeframe | Observed Content & Activity | Strategic Purpose |
| :--- | :--- | :--- | :--- |
| **Phase 1: Clickbait & Utility Apps** | Jul 2024 – Nov 2024 | Movie/series streaming apps, Instagram follower tools, viral quizzes, and clickbait articles. | Initial domain aging and organic traffic. |
| **Phase 2: Education & Gov Pivot** | May 2025 – Aug 2025 | Transition toward free online courses and public service queries. | Topical relevance for students and job seekers. |
| **Phase 3: Gambling & Homoglyph SEO Spam** | Nov 2025 – Dec 2025 | Multilingual spam pages in Russian, Greek, German, and Arabic promoting online casinos using homoglyph obfuscation. | Black-hat SEO / affiliate monetization. |
| **Phase 4: Rebrand & AI Content Farming** | Jan 2026 – Dec 2026 | Full site reset on **January 2, 2026**; AI content generation plugins publishing cloned internship and scholarship listings at scale. | Ad-tech monetization, view farming, and email capture. |

---

## 5. Infrastructure, Ad-Tech Ownership & Sister Domain (`darketer.com`)

* **Origin vs. Cloudflare Edge (`mego9.net`):** Registered **July 10, 2024**; previously exposed origin IP `92.113.28.222` (Hostinger, France) and external Mailchimp list (`ysea-yemen.us5.list-manage.com`, `u=6e5955e7b20c938ff43756581`), later migrated behind Cloudflare (`104.21.34.28`, `172.67.167.213`, `AS13335`) with `platform: hostinger`, `panel: hpanel`, `LiteSpeed` (`PHP/8.4.28`), and `cdn-reach.hostinger.com/js/embed.js`. Co-hosted sites on `92.113.28.222` (`alahramnews.com`, `sadaalahram.com`, `sadaaltaqa.com`) use separate AdSense ID `pub-2030757965820044`.
* **AdSense & Stack (`mego9.net`):** `ads.txt` confirms `google.com, pub-2161908968649941, DIRECT, f08c47fec0942fa0` (Jul 2025 – Oct 2026, replacing earlier `CA-PUB-3657337938144709` from Sep 2024). WordPress `7.1.5` running **NewsBT** (`v7.5.1`) and `gpt3-ai-content-generator`, with registered authors `daly-abdelnaby` (Gravatar MD5 `43b993409a3463732337dd33b3f87eda`) and `A******* E******` (Gravatar MD5 `34fbf259b98be4e4f8ae7086512779bd`).
* **Image Forensics (`mego9.net`):** Raw uploads revealed Picsart exports (`Picsart_26-01-02_13-35-31-512.jpg` with Android sRGB ICC and UGC asset ID `343681327081211`, plus May 2026 banners) and an iPhone screenshot (`IMG_1423.jpeg`, `1320x1626`, Apple Display P3).
* **`darketer.com` Attribution & Infrastructure:** Registered **March 10/11, 2022** via Cloudflare (`104.21.71.218`, `172.67.149.177`, `AS13335`), running WordPress + **NewsBT** + **Ezoic** + **Gatekeeper Consent** + AdSense IDs `pub-6644558441501035` and `pub-4152552776930088` + GA4 `G-01STLM1305`. Its RSS feed (`https://darketer.com/feed/`) embeds `https://www.facebook.com/DalyAbdElNaby?mibextid=ZbWKwL` as the official support team in standardized article footers.

---

## 6. Key Indicators & False-Positive Filtering

* **Confirmed Network:** `youtube.com/@Dalyjob`, TikTok (~750K), `t.me/s/DalyJobs`, `facebook.com/DalyAbdElNaby`, `lilnk.to/*`, `lnkd.in/dxsfNNGh`, `mego9.net` (`ca-pub-2161908968649941`), and `darketer.com` (`pub-6644558441501035`, `pub-4152552776930088`).
* **Filtered False Positives:** Username collisions for `ysea-yemen` across unrelated platforms and shared-hosting/edge neighbors were excluded after verification.
