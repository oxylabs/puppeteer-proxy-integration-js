# Oxylabs' Proxy Integration with Puppeteer

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=JavaScript&color=brightgreen" />](https://github.com/topics/javascript) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)
- [Requirements](#requirements)
- [Integrating Datacenter Proxies](#integrating-datacenter-proxies)
- [What is Puppeteer proxy integration?](#what-is-puppeteer-proxy-integration)
- [Integrating Residential Proxies](#integrating-residential-proxies)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)
This repository shows how to run [Puppeteer](https://pptr.dev/) through
[Oxylabs' proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877) — launching Chromium behind a proxy server, authenticating,
pulling a rotating address from the Proxy API, and pinning requests to a chosen country.

## What is Puppeteer proxy integration?

[Puppeteer](https://pptr.dev/) drives a headless Chrome or Chromium browser from Node.js.
Integrating a proxy means launching that browser with an Oxylabs exit node set as its proxy
server, so every request the page makes — the document, its scripts, its images — leaves through
that address.

Chromium takes the proxy as a launch argument and asks for credentials through an authentication
event, which is why the setup differs slightly between [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877) and
[Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877). Both are covered below, along with country-specific entry
nodes.

## Requirements

### Puppeteer
```bash
npm install puppeteer
```

## Integrating Datacenter Proxies 

### Getting a List of Proxies

Open the following URL in the browser and enter your credentials. You will see a list of proxies in plain text:

```
https://proxy.oxylabs.io/all
```

### Using Proxies

If you wish to select any of the provided proxies, save the proxy IP, along with the port in a variable.

To use all these proxies, first, save these proxies as an array in your code:

```javascript
let proxies = [
    '127.0.0.1:60000',
    '127.0.0.2:60000',
    '127.0.0.3:60000',
    '127.0.0.4:60000'
  ]
```

To select one of these proxies randomly, use the following line of code:

```JavaScript
var proxy = proxies[Math.floor(Math.random() * proxies.length)];
```

The proxy server you will use needs to be supplied as `--proxy-server` argument.

Create a variable that can contain all the arguments in an array.

Additionally, `launchOptions` can also contain other information, such as `headless` mode as following:

```JavaScript
const launchOptions = {
  // Set the proxy server to the server variable
  args: ['--proxy-server=' + proxy],

  // Set additional launch options here
  headless: false
};
```

After creating the `launchOptions` variable, create a `puppeteer` instance and launch the browser.

```javascript
const browser = await puppeteer.launch(launchOptions);
```

Finally, to authenticate using your credentials, call the `page.authenticate` function after creating a `page`.

```javascript
// Create a new page
const page = await browser.newPage();

// Set the username and password provided by Oxylabs
await page.authenticate({
  username: 'USERNAME',
  password: 'PASSWORD'
});
```

For the complete code sample, see [this file](datacenter_random.js).


## Integrating Residential Proxies

### Random Proxy Using the Proxy API
To get a random proxy, use the proxy server `pr.oxylabs.io:7777`.

As mentioned above, the proxy server you will use needs to be supplied as `--proxy-server` argument.

Create a variable that can contain all the arguments in an array.

Additionally, `launchOptions` can also contain other information, such as `headless` mode as following:

```JavaScript
const launchOptions = {
  // Set the proxy server to the server variable
  args: ['--proxy-server=pr.oxylabs.io:7777']
};
```

After creating the `launchOptions` variable, create a `puppeteer` instance and launch the browser.

```javascript
const browser = await puppeteer.launch(launchOptions);
```

Finally, to authenticate using your credentials, call the `page.authenticate` function after creating a `page`.

```javascript
// Create a new page
const page = await browser.newPage();

// Set the username and password provided by Oxylabs
await page.authenticate({
  username: 'USERNAME',
  password: 'PASSWORD'
});
```

For the complete code sample, see [this file](residential_random.js).

### Country Specific Proxies

If you wish to use country-specific proxies, all you need to do is change the `proxy` server.

For example, if you want to use a proxy for the United States, you can use the following code:

```javascript
const launchOptions = {
  args: ['--proxy-server=us-pr.oxylabs.io:10001']
};

```

In this example, `us-pr.oxylabs.io:10000` is the country specific entry point for the United States.

Another example is `gb-pr.oxylabs.io:20000`, which is the country specific entry point for the United Kingdom.

For a complete list of all entry points, see [Country Specific Entry Nodes](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877)

### Multiple Country Selection

To cover several markets without switching entry nodes, keep the rotating server and list up to 20 ISO 3166-1 alpha-2 country codes in the `cc` parameter of the username:

```javascript
const launchOptions = {
  args: ['--proxy-server=pr.oxylabs.io:7777']
};

await page.authenticate({
  username: 'customer-USERNAME-cc-DE,FR,GB,US,LT',
  password: 'PASSWORD'
});
```

Exit nodes are spread across the listed countries in proportion to the pool available in each. City, state, ZIP and ASN targeting do not apply alongside a country list. The feature covers Residential and Mobile Proxies — see the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877).

## Practical use cases

| Use case | What the integration gives you |
| --- | --- |
| Rendered page collection | A full Chromium render of a page, fetched through a chosen exit IP |
| Geo-targeted browsing | The same page loaded from a specific country entry node, to see the local version |
| Screenshot and PDF capture | A visual record of what the page looks like from a given market |
| Session-based flows | A multi-step journey held on a consistent IP, for pages that depend on earlier steps |
| Ad and content verification | What a page actually renders in a market, rather than what it is meant to render |
| Automated QA | A site exercised from several regions as part of a test suite |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Where do I put the proxy credentials?

Chromium does not accept a username and password in the `--proxy-server` argument. Authenticate with `page.authenticate({ username, password })` before the first navigation, as the examples below do.

### Should I use Datacenter or Residential Proxies?

Datacenter Proxies are faster and cheaper per request and suit high-volume collection. Residential Proxies use addresses assigned by consumer ISPs and suit targets that scrutinise the IP. Both are shown below.

### Can I give each browser page its own IP?

A proxy set with `--proxy-server` applies to the whole browser instance. To use different exit IPs at the same time, launch one browser per IP, or use the rotating endpoint so each new browser gets a fresh address.

### How do I target a specific country?

Use that country's entry node, for example `us-pr.oxylabs.io:10000`. The full list is in the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877).

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877) — the products used in this guide
- [Residential Proxies documentation](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877)
- [All proxy integrations](https://github.com/oxylabs/proxy-integrations) — the same guide for Selenium, Playwright, aiohttp, Scrapy and more
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-proxy-integration-js&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
