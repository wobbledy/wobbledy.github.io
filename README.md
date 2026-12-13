# wobbledy.com

The root of **wobbledy.com**: a "site in progress" page (the Wobbledy wordmark 3D-printing itself) until the real site is ready.

This is the GitHub Pages *user site* for the `wobbledy` account, so its custom domain also applies to every other repo's Pages site:

| Repo | URL |
|---|---|
| `wobbledy.github.io` (this one) | https://wobbledy.com/ |
| `portfolio` | https://wobbledy.com/portfolio/ |
| `weather-dashboard`, `Motivate-Me`, `work-day-scheduler`, … | https://wobbledy.com/&lt;repo&gt;/ |

Old `wobbledy.github.io/...` links redirect to the matching `wobbledy.com/...` URL automatically.

It's a single static `index.html` with no build step; Pages publishes `main` as-is. `.nojekyll` skips Jekyll processing.

## DNS (Cloudflare)

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `@` | 185.199.108.153 | DNS only |
| A | `@` | 185.199.109.153 | DNS only |
| A | `@` | 185.199.110.153 | DNS only |
| A | `@` | 185.199.111.153 | DNS only |
| AAAA | `@` | 2606:50c0:8000::153 | DNS only |
| AAAA | `@` | 2606:50c0:8001::153 | DNS only |
| AAAA | `@` | 2606:50c0:8002::153 | DNS only |
| AAAA | `@` | 2606:50c0:8003::153 | DNS only |
| CNAME | `www` | wobbledy.github.io | DNS only |

Keep these **DNS only** (grey cloud) so GitHub can issue and renew the HTTPS certificate. Mail (MX, SPF) and
`dash.wobbledy.com` are separate records and aren't affected.
