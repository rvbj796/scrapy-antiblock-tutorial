# DataImpulse Scrapy Tutorial: Stop Getting Blocked and Actually Scrape the Web

You set up your first Scrapy spider. It runs for about 30 seconds, pulls a handful of records, then dies with a 403 or a CAPTCHA wall. Sound familiar?

That's the gap nobody warns you about in the "hello world" Scrapy tutorials: the framework itself is excellent, but without a proxy layer behind it, you're basically walking up to a bank wearing a ski mask and wondering why security is looking at you funny. This guide closes that gap — you'll build a working Scrapy scraper from scratch, then wire it up to DataImpulse residential proxies so it can actually run at scale without getting banned after two minutes.

---

## Why Scrapy Gets Blocked (And What That Means for You)

Scrapy is async by design. It fires multiple concurrent requests and doesn't pause between them the way a human would. Websites notice. A single IP making 100+ requests a minute is a flashing "I am a bot" sign, and modern anti-bot systems — Cloudflare, DataDome, PerimeterX — don't need much more than that to drop the hammer.

The traditional advice is to add delays and rotate user agents. That buys maybe five minutes. The real fix is rotating your IP address so that from the server's perspective, every few requests looks like a different person browsing from a different city. That's what proxies do, and residential proxies do it best because they use IPs assigned to real household devices — which are nearly impossible to distinguish from legitimate traffic.

---

## Step 1: Install Scrapy and Create Your First Project

Before any proxy magic, you need a working project. Open your terminal and install Scrapy:

bash
pip install scrapy


Once it's installed, create a new project:

bash
scrapy startproject scrapyproject
cd scrapyproject


This scaffolds the standard Scrapy directory structure — `settings.py`, `middlewares.py`, `items.py`, and a `spiders/` folder. Most of the interesting proxy configuration happens in `settings.py` and `middlewares.py`.

### Generate Your First Spider

Navigate into the project folder and generate a spider. For this tutorial we'll scrape **Books to Scrape**, a safe practice site:

bash
scrapy genspider books books.toscrape.com


This creates `spiders/books.py`. Open it and replace the default content with this:

python
import scrapy

class BooksSpider(scrapy.Spider):
    name = 'books'

    def start_requests(self):
        start_urls = ['http://books.toscrape.com/']
        for url in start_urls:
            yield scrapy.Request(url=url, callback=self.parse)

    def parse(self, response):
        for article in response.css('article.product_pod'):
            yield {
                'title': article.css("h3 > a::attr(title)").extract_first(),
                'price': article.css(".price_color::text").extract_first()
            }


Run it:

bash
scrapy crawl books


Or save to CSV:

bash
scrapy crawl books -o books.csv


That's your baseline. It works on Books to Scrape because that site doesn't block anything. Real targets will. That's where the next section comes in.

---

## Step 2: Get DataImpulse Proxies

You need a proxy provider that hands you residential IPs — not datacenter IPs, which get flagged almost immediately on protected sites.

👉 [Sign up for DataImpulse and grab your proxy credentials](https://dataimpulse.com/?aff=86938)

DataImpulse operates on a pay-as-you-go model, meaning you pay for the traffic you actually use, and unused bandwidth never expires. For a Scrapy tutorial like this, the Intro plan gets you started for $5 (5 GB of residential traffic). For larger scraping jobs, there are bigger tiers that drop the per-GB cost.

After signing up, navigate to your dashboard and note down:

- **Proxy host**: `gw.dataimpulse.com`
- **Port**: `823`
- **Username**: your proxy plan username
- **Password**: your proxy plan password

These four pieces are everything Scrapy needs to route traffic through DataImpulse.

---

## Step 3: Add Proxies to Scrapy — Two Methods

There are two standard ways to integrate proxies with Scrapy: per-request and via middleware. Each has its place.

### Method 1: Proxy as a Request Parameter (Quick and Direct)

The simplest approach — pass proxy credentials directly in the request's `meta` dict:

python
import scrapy

class BooksSpider(scrapy.Spider):
    name = 'books'

    def start_requests(self):
        start_urls = ['http://books.toscrape.com/']
        for url in start_urls:
            yield scrapy.Request(
                url=url,
                callback=self.parse,
                meta={"proxy": "http://YourProxyPlanUsername:YourProxyPlanPassword@gw.dataimpulse.com:823"},
            )

    def parse(self, response):
        for article in response.css('article.product_pod'):
            yield {
                'title': article.css("h3 > a::attr(title)").extract_first(),
                'price': article.css(".price_color::text").extract_first()
            }


Replace `YourProxyPlanUsername` and `YourProxyPlanPassword` with your actual DataImpulse credentials.

This method is great for quick tests or when different spiders need different proxies. The downside: you have to touch every spider if credentials change.

### Method 2: Custom Proxy Middleware (The Production Way)

For anything beyond testing, put proxy logic in middleware. It centralizes credential management and applies to all spiders automatically.

**Step A: Write the middleware** in `middlewares.py`:

python
class DataImpulseProxyMiddleware(object):
    @classmethod
    def from_crawler(cls, crawler):
        return cls(crawler.settings)

    def __init__(self, settings):
        self.username = settings.get('PROXY_USER')
        self.password = settings.get('PROXY_PASSWORD')
        self.url = settings.get('PROXY_URL')
        self.port = settings.get('PROXY_PORT')

    def process_request(self, request, spider):
        host = f'http://{self.username}:{self.password}@{self.url}:{self.port}'
        request.meta['proxy'] = host


**Step B: Register it in `settings.py`**:

python
PROXY_USER = 'YourProxyPlanUsername'
PROXY_PASSWORD = 'YourProxyPlanPassword'
PROXY_URL = 'gw.dataimpulse.com'
PROXY_PORT = '823'

DOWNLOADER_MIDDLEWARES = {
    'scrapyproject.middlewares.DataImpulseProxyMiddleware': 100,
    'scrapy.downloadermiddlewares.httpproxy.HttpProxyMiddleware': 110,
}


Run your spider exactly as before with `scrapy crawl books` — the middleware handles everything silently. Change credentials? Update `settings.py` once. Done.

---

## Step 4: Rotating Proxies for Heavy-Duty Scraping

A single proxy endpoint still means one IP per time window. For high-volume scraping, you want IP rotation — a fresh address for every request or every N requests.

DataImpulse's residential endpoint already does automatic rotation at the gateway level, which means you get a new IP per request without any extra configuration just by hitting `gw.dataimpulse.com:823`. But if you want granular control — or you want to build a pool from specific IPs — use the `scrapy-rotating-proxies` package.

Install it:

bash
pip install scrapy-rotating-proxies


Build a proxy list in `settings.py`. You can mix DataImpulse's rotating endpoint with specific sticky session IPs:

python
ROTATING_PROXY_LIST = [
    'http://YourProxyPlanUsername:YourProxyPlanPassword@gw.dataimpulse.com:823',
    'http://YourProxyPlanUsername:YourProxyPlanPassword@gw.dataimpulse.com:10000',
    # Add specific IPs for sticky sessions if needed
]

DOWNLOADER_MIDDLEWARES = {
    'rotating_proxies.middlewares.RotatingProxyMiddleware': 610,
    'rotating_proxies.middlewares.BanDetectionMiddleware': 620,
}


Or load proxies from a file:

python
ROTATING_PROXY_LIST_PATH = '/path/to/proxieslist.txt'


The `BanDetectionMiddleware` automatically retires IPs that return ban signals (403s, CAPTCHAs, etc.) and moves on to the next one. Paired with DataImpulse's 90M+ IP pool, you rarely run out.

---

## Step 5: User-Agent Rotation and Other Anti-Detection Tweaks

Proxies solve the IP problem but they're not the whole picture. Websites also look at your request headers — especially the `User-Agent` string.

A raw Scrapy request sends something like `Scrapy/2.x (+https://scrapy.org)` as its user agent, which screams bot. Fix it in `settings.py`:

python
USER_AGENT = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36'


Better yet, rotate user agents with `scrapy-fake-useragent`:

bash
pip install scrapy-fake-useragent


python
DOWNLOADER_MIDDLEWARES = {
    'scrapy.downloadermiddlewares.useragent.UserAgentMiddleware': None,
    'scrapy_fake_useragent.middleware.RandomUserAgentMiddleware': 400,
    # ... your proxy middleware
}


A few other `settings.py` tweaks worth making:

python
DOWNLOAD_DELAY = 1         # 1-second pause between requests
RANDOMIZE_DOWNLOAD_DELAY = True
CONCURRENT_REQUESTS = 8    # Don't hammer a single domain
AUTOTHROTTLE_ENABLED = True


These don't replace proxies — they complement them. You want to look like slow, polite, human traffic coming from many different IPs.

---

## DataImpulse Proxy Plans — Full Comparison

DataImpulse prices by traffic volume with no monthly fees and no expiration dates. Here's the complete breakdown across proxy types:

### Residential Proxies

| Plan | Traffic | Price | Per GB | Purchase |
|------|---------|-------|--------|----------|
| Intro | 5 GB | $5 | $1.00/GB |  [Get Intro Plan](https://dataimpulse.com/?aff=86938) |
| Basic | 50 GB | $50 | $1.00/GB |  [Get Basic Plan](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $800 | $0.80/GB |  [Get Advanced Plan](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $4,000 | Custom |  [Contact Sales](https://dataimpulse.com/?aff=86938) |

### Datacenter Proxies

| Plan | Traffic | Price | Per GB | Purchase |
|------|---------|-------|--------|----------|
| Intro | 10 GB | $5 | $0.50/GB |  [Get Intro Plan](https://dataimpulse.com/?aff=86938) |
| Basic | 100 GB | $50 | $0.50/GB |  [Get Basic Plan](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $450 | $0.45/GB |  [Get Advanced Plan](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $2,250 | Custom |  [Contact Sales](https://dataimpulse.com/?aff=86938) |

### Mobile Proxies

| Plan | Traffic | Price | Per GB | Purchase |
|------|---------|-------|--------|----------|
| Intro | 2.5 GB | $5 | $2.00/GB |  [Get Intro Plan](https://dataimpulse.com/?aff=86938) |
| Basic | 25 GB | $50 | $2.00/GB |  [Get Basic Plan](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $1,600 | $1.60/GB |  [Get Advanced Plan](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $8,000 | Custom |  [Contact Sales](https://dataimpulse.com/?aff=86938) |

### Premium Residential Proxies

| Plan | Traffic | Price | Per GB | Purchase |
|------|---------|-------|--------|----------|
| Intro | 1 GB | $5 | $5.00/GB |  [Get Intro Plan](https://dataimpulse.com/?aff=86938) |
| Basic | 10 GB | $50 | $5.00/GB |  [Get Basic Plan](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $20,000 | Custom |  [Contact Sales](https://dataimpulse.com/?aff=86938) |

**Which type should Scrapy users pick?** For most web scraping, residential proxies are the sweet spot — they offer the best balance of anonymity and cost. Datacenter proxies are faster and cheaper but get blocked more easily on sites with serious anti-bot protection. Mobile proxies are overkill for most use cases but useful if you're scraping mobile-specific content or dealing with carriers that gate certain data. Premium Residential is for high-stakes projects requiring maximum success rates and a dedicated account manager.

All plans include HTTP(S) and SOCKS5 support, rotating and sticky sessions, API access, IP whitelisting, country/state/city/ASN targeting, and 24/7 human support.

👉 [Start with $5 and 5 GB of residential traffic — no subscription required](https://dataimpulse.com/?aff=86938)

---

## Common Scrapy Errors and How to Fix Them

Even with proxies set up, things go sideways. Here's what you'll actually encounter:

**`ConnectionRefusedError` or `TCPTimedOutError`**: The proxy itself isn't responding. Check that your credentials are correct and the endpoint/port match what's in your DataImpulse dashboard. Also ensure your `HttpProxyMiddleware` is enabled and hasn't been accidentally disabled.

**Still getting 403s after adding proxies**: The proxy works but the target is fingerprinting your requests beyond the IP. Add user-agent rotation, check if cookies are being managed properly, and consider adding a `DOWNLOAD_DELAY`.

**`robots.txt` warnings**: By default Scrapy respects `robots.txt`. If you've confirmed you're allowed to scrape the target, you can override with `ROBOTSTXT_OBEY = False` in `settings.py`.

**Middleware order conflicts**: Scrapy applies middlewares in ascending numerical order. If your proxy middleware is set to `100` and `HttpProxyMiddleware` to `110`, proxy middleware runs first — which is what you want. Flip those numbers and your custom proxy never fires.

**Low scrape success rate despite proxies**: Try switching from datacenter to residential proxies in DataImpulse's dashboard — many modern sites specifically block datacenter IP ranges.

---

## Putting It All Together: A Production-Ready Spider

Here's everything combined — proxy middleware, user-agent rotation, delays, and the full spider:

**`settings.py`** (key parts):

python
PROXY_USER = 'YourProxyPlanUsername'
PROXY_PASSWORD = 'YourProxyPlanPassword'
PROXY_URL = 'gw.dataimpulse.com'
PROXY_PORT = '823'

DOWNLOADER_MIDDLEWARES = {
    'scrapy.downloadermiddlewares.useragent.UserAgentMiddleware': None,
    'scrapy_fake_useragent.middleware.RandomUserAgentMiddleware': 400,
    'scrapyproject.middlewares.DataImpulseProxyMiddleware': 100,
    'scrapy.downloadermiddlewares.httpproxy.HttpProxyMiddleware': 110,
}

DOWNLOAD_DELAY = 1
RANDOMIZE_DOWNLOAD_DELAY = True
CONCURRENT_REQUESTS = 8
AUTOTHROTTLE_ENABLED = True
ROBOTSTXT_OBEY = True


**`middlewares.py`**:

python
class DataImpulseProxyMiddleware(object):
    @classmethod
    def from_crawler(cls, crawler):
        return cls(crawler.settings)

    def __init__(self, settings):
        self.username = settings.get('PROXY_USER')
        self.password = settings.get('PROXY_PASSWORD')
        self.url = settings.get('PROXY_URL')
        self.port = settings.get('PROXY_PORT')

    def process_request(self, request, spider):
        host = f'http://{self.username}:{self.password}@{self.url}:{self.port}'
        request.meta['proxy'] = host


Run it with `scrapy crawl books -o output.csv` and watch it go.

---

## What Makes DataImpulse a Good Fit for Scrapy Projects

A few things genuinely stand out after comparing proxy providers:

The **pay-as-you-go model with no expiration** is rare. Most competitors charge monthly and your unused bandwidth evaporates at the end of the billing cycle. DataImpulse's traffic never expires, so if your scraping job takes three months, you're not hemorrhaging money on idle bandwidth.

The **90M+ residential IP pool across 195 countries** means meaningful geographic distribution. You can target country-level, state-level, city-level, or even ASN-level — useful when scraping e-commerce sites that vary pricing by region, or when you need to appear as traffic from a specific ISP.

The **$1/GB entry price for residential proxies** is competitive. Plenty of providers charge $3-8/GB for comparable residential traffic quality.

And for anything going wrong, there's **24/7 human support** — which sounds obvious until you're debugging a production scrape at 2 AM and realize you've been chatting with a bot at every other provider.

---

## Frequently Asked Questions

**Do I need a proxy for every Scrapy project?**
Not for simple, low-volume scraping of sites that welcome bots (like documentation sites or data dumps). Once you're sending hundreds of requests per hour to sites with anti-bot protection, you need rotating residential proxies.

**Can DataImpulse proxies handle HTTPS targets?**
Yes — DataImpulse supports both HTTP(S) and SOCKS5 protocols. Set your proxy URL to `http://` and Scrapy will automatically use CONNECT tunneling for HTTPS targets.

**What's the difference between rotating and sticky sessions?**
Rotating sessions assign a new IP with each request — best for bulk scraping where each request is independent. Sticky sessions keep the same IP for up to 30 minutes — necessary for sites that require login sessions or multi-step flows where you need consistency within a session.

**How do I target a specific country with DataImpulse?**
Append country targeting to the hostname: `gw.dataimpulse.com` becomes `<countrycode>.gw.dataimpulse.com` (e.g., `us.gw.dataimpulse.com` for US IPs). Refer to the DataImpulse documentation for the full list of targeting parameters.

---

Whether you're pulling pricing data, monitoring competitors, or aggregating public records, the combination of Scrapy's async architecture and DataImpulse's residential IP pool handles the job. The setup takes maybe 20 minutes once — and it runs quietly in the background after that.

👉 [Get started with DataImpulse — residential proxies from $1/GB, no monthly fees](https://dataimpulse.com/?aff=86938)
