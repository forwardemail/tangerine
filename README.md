<h1 align="center">
  <a href="https://github.com/forwardemail/nodejs-dns-over-https-tangerine"><img src="https://raw.githubusercontent.com/forwardemail/nodejs-dns-over-https-tangerine/main/media/header.png" alt="Tangerine" /></a>
</h1>
<div align="center">
  <a href="https://github.com/forwardemail/nodejs-dns-over-https-tangerine/actions/workflows/ci.yml"><img src="https://github.com/forwardemail/nodejs-dns-over-https-tangerine/actions/workflows/ci.yml/badge.svg" alt="build status" /></a>
  <a href="https://github.com/sindresorhus/xo"><img src="https://img.shields.io/badge/code_style-XO-5ed9c7.svg" alt="code style" /></a>
  <a href="https://github.com/prettier/prettier"><img src="https://img.shields.io/badge/styled_with-prettier-ff69b4.svg" alt="styled with prettier" /></a>
  <a href="https://lass.js.org"><img src="https://img.shields.io/badge/made_with-lass-95CC28.svg" alt="made with lass" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/forwardemail/nodejs-dns-over-https-tangerine.svg" alt="license" /></a>
  <a href="https://npm.im/tangerine"><img src="https://img.shields.io/npm/dt/tangerine.svg" alt="npm downloads" /></a>
</div>
<br />
<div align="center">
  🍊 <a href="https://github.com/forwardemail/nodejs-dns-over-https-tangerine" target="_blank">Tangerine</a> is the best <a href="https://nodejs.org" target="_blank">Node.js</a> drop-in replacement for <a href="https://nodejs.org/api/dns.html#resolveroptions" target="_blank">dns.promises.Resolver</a> using <a href="https://en.wikipedia.org/wiki/DNS_over_HTTPS" target="_blank">DNS over HTTPS</a> ("DoH") via <a href="https://github.com/nodejs/undici" target="_blank">undici</a> with built-in retries, timeouts, smart server rotation, <a href="https://developer.mozilla.org/en-US/docs/Web/API/AbortController" target="_blank">AbortControllers</a>, and caching support for multiple backends (with TTL and purge support).
</div>
<hr />
<div align="center">
  ⚡ <a href="#tangerine-benchmarks"><i><u><strong>AS FAST AS</strong></u></i></a> native <a href="https://nodejs.org/api/dns.html" target="_blank">Node.js <code>dns</code></a>! 🚀 &bull; Supports Node v18+ with ESM/CJS &bull; Made for <a href="https://forwardemail.net" target="_blank"><strong>Forward Email</strong></a>.
</div>
<hr />


## Table of Contents

* [Install](#install)
* [Foreword](#foreword)
  * [What is this project about](#what-is-this-project-about)
  * [Why integrate DNS over HTTPS](#why-integrate-dns-over-https)
  * [What does this mean](#what-does-this-mean)
  * [What projects were used for inspiration](#what-projects-were-used-for-inspiration)
* [Features](#features)
* [Usage and Examples](#usage-and-examples)
  * [ECMAScript modules (ESM)](#ecmascript-modules-esm)
  * [CommonJS (CJS)](#commonjs-cjs)
* [API](#api)
  * [`new Tangerine(options[, request])`](#new-tangerineoptions-request)
  * [`tangerine.cancel()`](#tangerinecancel)
  * [`tangerine.getServers()`](#tangerinegetservers)
  * [`tangerine.lookup(hostname[, options])`](#tangerinelookuphostname-options)
  * [`tangerine.lookupService(address, port[, abortController, purgeCache])`](#tangerinelookupserviceaddress-port-abortcontroller-purgecache)
  * [`tangerine.resolve(hostname[, rrtype, options, abortController])`](#tangerineresolvehostname-rrtype-options-abortcontroller)
  * [`tangerine.resolve4(hostname[, options, abortController])`](#tangerineresolve4hostname-options-abortcontroller)
  * [`tangerine.resolve6(hostname[, options, abortController])`](#tangerineresolve6hostname-options-abortcontroller)
  * [`tangerine.resolveAny(hostname[, options, abortController])`](#tangerineresolveanyhostname-options-abortcontroller)
  * [`tangerine.resolveCaa(hostname[, options, abortController]))`](#tangerineresolvecaahostname-options-abortcontroller)
  * [`tangerine.resolveCname(hostname[, options, abortController]))`](#tangerineresolvecnamehostname-options-abortcontroller)
  * [`tangerine.resolveMx(hostname[, options, abortController]))`](#tangerineresolvemxhostname-options-abortcontroller)
  * [`tangerine.resolveNaptr(hostname[, options, abortController]))`](#tangerineresolvenaptrhostname-options-abortcontroller)
  * [`tangerine.resolveNs(hostname[, options, abortController]))`](#tangerineresolvenshostname-options-abortcontroller)
  * [`tangerine.resolvePtr(hostname[, options, abortController]))`](#tangerineresolveptrhostname-options-abortcontroller)
  * [`tangerine.resolveSoa(hostname[, options, abortController]))`](#tangerineresolvesoahostname-options-abortcontroller)
  * [`tangerine.resolveSrv(hostname[, options, abortController]))`](#tangerineresolvesrvhostname-options-abortcontroller)
  * [`tangerine.resolveTxt(hostname[, options, abortController]))`](#tangerineresolvetxthostname-options-abortcontroller)
  * [`tangerine.resolveCert(hostname[, options, abortController]))`](#tangerineresolvecerthostname-options-abortcontroller)
  * [`tangerine.resolveTlsa(hostname[, options, abortController]))`](#tangerineresolvetlsahostname-options-abortcontroller)
  * [`tangerine.reverse(ip[, abortController, purgeCache])`](#tangerinereverseip-abortcontroller-purgecache)
  * [`tangerine.setDefaultResultOrder(order)`](#tangerinesetdefaultresultorderorder)
  * [`tangerine.setServers(servers)`](#tangerinesetserversservers)
  * [`tangerine.spoofPacket(hostname, rrtype, answers[, json, expires = 30000])`](#tangerinespoofpackethostname-rrtype-answers-json-expires--30000)
* [Options](#options)
* [Cache](#cache)
* [Compatibility](#compatibility)
* [Debugging](#debugging)
* [Benchmarks](#benchmarks)
  * [Tangerine Benchmarks](#tangerine-benchmarks)
  * [HTTP Library Benchmarks](#http-library-benchmarks)
* [Contributors](#contributors)
* [License](#license)


## Install

```sh
npm install tangerine undici
```

```diff
-import dns from 'dns';
+import Tangerine from 'tangerine';

- const resolver = new dns.promises.Resolver();
+const resolver = new Tangerine();
```


## Foreword

### What is this project about

Our team at [Forward Email](https://forwardemail.net) (100% open-source and privacy-focused email service) needed a better solution for DNS.

After years of using the Node.js internal DNS module, we ran into these recurring patterns:

* [Cloudflare](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/) and [Google](https://developers.google.com/speed/public-dns/docs/doh/) now have DNS over HTTPS servers ("DoH") available – and browsers such as Mozilla Firefox now have it [enabled by default](https://support.mozilla.org/en-US/kb/firefox-dns-over-https).
* DNS cache consistency across multiple servers cannot be easily accomplished using packages such as `unbound`, `dnsmasq`, and `bind` – and configuring `/etc/resolv.conf` across multiple Ubuntu versions is not enjoyable (even with Ansible).  Maintaining logic at the application layer is much easier from a development, deployment, and maintenance perspective.
* Privacy, security, and caching approaches needed to be constantly scaled, re-written, and re-configured.
* Our development teams would encounter unexpected 75 second delays while making DNS requests (if they were connected to a VPN and forgot they were behind blackholed DNS servers – and attempting to use patterns such as `dns.setServers(['1.1.1.1'])`).  The default timeout if you are behind a blackholed DNS server in Node.js is 75 seconds (due to `c-ares` under the hood with `5`, `10`, `20`, and `40` second retry backoff timeout strategy).
* There are **zero existing** DNS over HTTPS ("DoH") Node.js npm packages that:
  * Utilize modern open-source software under the MIT license and are currently maintained.
    * Once popular packages such as [native-dns](https://github.com/tjfontaine/node-dns/issues/111) and [dnscached](https://github.com/yahoo/dnscache/issues/28) are archived or deprecated.
    * [Other packages](https://www.npmjs.com/search?q=dns%20cache) only provide `lookup` functions, have a limited sub-set of methods such as [@zeit/dns-cached-resolver](https://github.com/vercel/dns-cached-resolve), or are unmaintained.
  * Act as a 1:1 drop-in replacement for `dns.promises.Resolver` with DNS over HTTPS ("DoH").
  * Support caching for multiple backends (with TTL and purge support), retries, smart server rotation, and [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) usage.
  * Provide out of the box support for both ECMAScript modules (ESM) **and** CommonJS (CJS) (see discussions [for](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c) and [against](https://gist.github.com/joepie91/bca2fda868c1e8b2c2caf76af7dfcad3)).
* The native Node.js `dns` module does not support caching out of the box – which is a [highly requested feature](https://github.com/nodejs/node/issues/5893) (but belongs in userland).
* Writing tests against DNS-related infrastructure requires either hacky DNS mocking or a DNS server (manipulating cache is much easier).
* <u>**The Node.js community is lacking a high-quality and dummy-proof userland DNS package with sensible defaults.**</u>

### Why integrate DNS over HTTPS

> With DNS over HTTPS (DoH), DNS queries and responses are encrypted and sent via the HTTP or HTTP/2 protocols. DoH ensures that attackers cannot forge or alter DNS traffic. DoH uses port 443, which is the standard HTTPS traffic port, to wrap the DNS query in an HTTPS request. DNS queries and responses are camouflaged within other HTTPS traffic, since it all comes and goes from the same port. – [Cloudflare](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/)

> DNS over HTTPS (DoH) is a protocol for performing remote [Domain Name System](https://en.wikipedia.org/wiki/Domain_Name_System) (DNS) resolution via the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocol. A goal of the method is to increase user privacy and security by preventing eavesdropping and manipulation of DNS data by [man-in-the-middle attacks](https://en.wikipedia.org/wiki/Man-in-the-middle_attacks) by using the HTTPS protocol to [encrypt](https://en.wikipedia.org/wiki/Encrypt) the data between the DoH client and the DoH-based [DNS resolver](https://en.wikipedia.org/wiki/DNS_resolver). – [Wikipedia](https://en.wikipedia.org/wiki/DNS_over_HTTPS)

### What does this mean

[We're](https://forwardemail.net) the <i>only</i> email service provider that is 100% open-source *and* uses DNS over HTTPS ("DoH") throughout their entire infrastructure.  We've open-sourced this project – which means you can integrate DNS over HTTPS ("DoH") by simply using :tangerine: Tangerine.  Its documentation below includes [Features](#features), [Usage and Examples](#usage-and-examples), [API](#api), [Options](#options), and [Benchmarks](#tangerine-benchmarks).

### What projects were used for inspiration

Thanks to the authors of [dohdec](https://github.com/hildjj/dohdec), [dns-packet](https://github.com/mafintosh/dns-packet), [dns2](https://github.com/song940/node-dns), and [native-dnssec-dns](https://github.com/EduardoRuizM/native-dnssec-dns) – which made this project possible and were used for inspiration.


## Features

:tangerine: Tangerine is a 1:1 **drop-in replacement with DNS over HTTPS ("DoH")** for [dns.promises.Resolver](https://nodejs.org/api/dns.html#resolveroptions):

* All options and defaults for `new dns.promises.Resolver()` are available in `new Tangerine()`.
* Instances of `Tangerine` are also instances of `dns.promises.Resolver` as this class `extends` from it.  This makes it compatible with [cacheable-lookup](https://github.com/szmarczak/cacheable-lookup).
* HTTP error codes are mapped to DNS error codes (the error `code` and `errno` properties will appear as if they're from `dns` usage).  This is a configurable option enabled by default (see `returnHTTPErrors` option).
* If you need callbacks, then use [util.callbackify](https://nodejs.org/api/util.html#utilcallbackifyoriginal) (e.g. `const resolveTxt = callbackify(tangerine.resolveTxt)`).

We have also added several improvements and new features:

* Default name servers used have been set to [Cloudflare's](https://1.1.1.1/) (`['1.1.1.1', '1.0.0.1']`) (as opposed to the system default – which is often set to a default which is not privacy-focused or simply forgotten to be set by DevOps teams).  You may also want to use [Cloudflare's Malware and Adult Content Blocking](https://blog.cloudflare.com/introducing-1-1-1-1-for-families/) DNS server addresses instead.
* You can pass a custom `servers` option (as opposed to having to invoke `dns.setServers(...)` or `resolver.setServers(...)`).
* `lookup` and `lookupService` methods have been added (these are not in the original `dns.promises.Resolver` instance methods).
* [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) support has been added to all DNS request methods (you can also pass your own).
* The method `cancel()` will signal `"abort"` to all AbortController signals created for existing requests and handle cleanup.
* An `ecsClientSubnet` option has been added to all methods accepting an `options` object for [RFC 7871](https://datatracker.ietf.org/doc/html/rfc7871) client subnet querying (this includes `resolve4` and `resolve6`).
* If you have multiple DNS servers configured (e.g. `tangerine.setServers(['1.1.1.1', '1.0.0.1', '8.8.8.8', '8.8.4.4'])`) – and if any of these servers have repeated errors, then they will be bumped to the end of the list (e.g. if `1.1.1.1` has errors, then the updated in-memory `Set` for future requests will be `['1.0.0.1', '8.8.8.8', '8.8.4.4', '1.1.1.1']`).  This "smart server rotation" behavior can be disabled (see `smartRotate` option) – but it is discouraged, as the original behavior of [c-ares](https://c-ares.org/) does not rotate as such.
* Each server is tried as many times as `tries` when a request to it times out or fails with a retryable error (waiting twice as long each time), and then the next server is asked.  A server that is rate limiting (HTTP 429), unavailable (HTTP 503), refusing connections (`ECONNREFUSED`) or unreachable (`ENETUNREACH`) is not asked again: the next server is asked at once.  As with [c-ares](https://c-ares.org/), an answer of `SERVFAIL` or `REFUSED` is only used when no other server answers.
* Debug via `NODE_DEBUG=tangerine node app.js` flag (uses [util.debuglog](https://nodejs.org/api/util.html#utildebuglogsection-callback)).
* The method `setLocalAddress()` will parse the IP address and port properly to pass along for use with the agent as `localAddress` and `localPort`.  If you require IPv6 addresses with ports, you must encode it as `[IPv6]:PORT` ([similar to RFC 3986](https://serverfault.com/a/205794)).

All existing <code>syscall</code> values have been preserved:

* `resolveAny` → `queryAny`
* `resolve4` → `queryA`
* `resolve6` → `queryAaaa`
* `resolveCaa` → `queryCaa`
* `resolveCname` → `queryCname`
* `resolveMx` → `queryMx`
* `resolveNs` → `queryNs`
* `resolveNs` → `queryNs`
* `resolveTxt` → `queryTxt`
* `resolveSrv` → `querySrv`
* `resolvePtr` → `queryPtr`
* `resolveNaptr` → `queryNaptr`
* `resolveSoa` → `querySoa`
* `reverse` → `getHostByAddr`


## Usage and Examples

### ECMAScript modules (ESM)

```js
// app.mjs

import Tangerine from 'tangerine';

const tangerine = new Tangerine();
// or `const resolver = new Tangerine()`

tangerine.resolve('forwardemail.net').then(console.log);
```

### CommonJS (CJS)

```js
// app.js

const Tangerine = require('tangerine');

const tangerine = new Tangerine();
// or `const resolver = new Tangerine()`

tangerine.resolve('forwardemail.net').then(console.log);
```


## API

### `new Tangerine(options[, request])`

* The `request` argument is a `Function` that defaults to [undici.request](https://undici.nodejs.org/#/?id=undicirequesturl-options-promise).
  * This is an HTTP library request async or Promise returning function to be used for making requests.

  * You could alternatively use [got](https://github.com/sindresorhus/got) or any other HTTP library of your choice that accepts `fn(url, options)`.  However, we suggest to stick with the default of `undici` due to these [benchmark tests](http-library-benchmarks).

    ```js
    const tangerine = new Tangerine(
      {
        requestOptions: {
          responseType: 'buffer',
          decompress: false,
          retry: {
            limit: 0
          }
        }
      },
      got
    );
    ```

  * It should return an object with `body`, `headers`, and either a `status` or `statusCode` property.

  * The `body` property returned should be either a `Buffer` or `Stream`.

  * Specify default request options based off the library under `requestOptions` below
* Instance methods of [dns.promises.Resolver](https://nodejs.org/api/dns.html) are mirrored to :tangerine: Tangerine.
* Resolver methods accept an optional `abortController` argument, which is an instance of [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController).  Note that :tangerine: Tangerine manages `AbortController` usage internally – so you most likely won't need to pass your own (see [index.js](https://github.com/forwardemail/nodejs-dns-over-https-tangerine/blob/main/index.js) for more insight).
* Resolver methods that accept `options` argument also accept an optional `options.purgeCache` option.
* Resolver methods support a `purgeCache` option as either `options.purgeCache` (Boolean) via `options` argument or `purgeCache` (Boolean) argument – see [API](#api) and [Cache](#cache) for more insight.
  * If set to `true`, then the result will be re-queried and re-cached – see [Cache](#cache) documentation for more insight.
* Instances of `new Tangerine()` are instances of `dns.promises.Resolver` via `class Tangerine extends dns.promises.Resolver { ... }` (namely for compatibility with projects such as [cacheable-lookup](https://github.com/szmarczak/cacheable-lookup)).
* See the complete list of [Options](#options) below.
* Any `rrtype` from the list at <https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml#dns-parameters-4> is supported (unlike the native Node.js DNS module which only supports a limited set).

### `tangerine.cancel()`

### `tangerine.getServers()`

### `tangerine.lookup(hostname[, options])`

### `tangerine.lookupService(address, port[, abortController, purgeCache])`

### `tangerine.resolve(hostname[, rrtype, options, abortController])`

Tangerine supports the following additional properties in the `options` Object argument:

* `ecsSubnet` (String) - EDNS Client Subnet (ECS) option for geolocation-aware DNS responses.
* `purgeCache` (Boolean) - If `true`, bypass and refresh the cached result.
* `dnssecSecure` (Boolean) - If `true`, set the EDNS0 DO (DNSSEC OK) flag in the outgoing DoH query and return a `{ secure, answers }` object instead of the normal result array. The `secure` property is `true` when the upstream resolver (Cloudflare/Google) has validated the response via DNSSEC (i.e. the AD flag is set). This is useful for [RFC 7672 Section 2.2.2](https://datatracker.ietf.org/doc/html/rfc7672#section-2.2.2) DANE implementations that need to check whether an MX host's zone is DNSSEC-signed before attempting TLSA lookups.

```js
const tangerine = new Tangerine();

// Check if a domain's zone is DNSSEC-signed
const result = await tangerine.resolve('cloudflare.com', 'A', { dnssecSecure: true });
console.log(result);
// { secure: true, answers: [{ name: 'cloudflare.com', type: 'A', ... }] }

// Non-DNSSEC zone
const result2 = await tangerine.resolve('google.com', 'A', { dnssecSecure: true });
console.log(result2);
// { secure: false, answers: [{ name: 'google.com', type: 'A', ... }] }
```

### `tangerine.resolve4(hostname[, options, abortController])`

Tangerine supports a new `ecsSubnet` property in the `options` Object argument.

### `tangerine.resolve6(hostname[, options, abortController])`

Tangerine supports a new `ecsSubnet` property in the `options` Object argument.

### `tangerine.resolveAny(hostname[, options, abortController])`

### `tangerine.resolveCaa(hostname[, options, abortController]))`

### `tangerine.resolveCname(hostname[, options, abortController]))`

### `tangerine.resolveMx(hostname[, options, abortController]))`

### `tangerine.resolveNaptr(hostname[, options, abortController]))`

### `tangerine.resolveNs(hostname[, options, abortController]))`

### `tangerine.resolvePtr(hostname[, options, abortController]))`

### `tangerine.resolveSoa(hostname[, options, abortController]))`

### `tangerine.resolveSrv(hostname[, options, abortController]))`

### `tangerine.resolveTxt(hostname[, options, abortController]))`

### `tangerine.resolveCert(hostname[, options, abortController]))`

This function returns a Promise that resolves with an Array with parsed values from results:

```js
[
  {
    algorithm: 0,
    certificate: 'MIIEoTCCA4mgAwIBAgICAacwDQYJKoZIhvcNAQELBQAwgY0xCzAJBgNVBAYTAlVTMQswCQYDVQQIDAJNRDEOMAwGA1UEBwwFQm95ZHMxEzARBgNVBAoMCkRyYWplciBMTEMxIjAgBgNVBAMMGWludGVybWVkaWF0ZS5oZWFsdGhpdC5nb3YxKDAmBgkqhkiG9w0BCQEWGWludGVybWVkaWF0ZS5oZWFsdGhpdC5nb3YwHhcNMTgwOTI1MTgyNDIzWhcNMjgwOTIyMTgyNDIzWjB7MQswCQYDVQQGEwJVUzELMAkGA1UECAwCTUQxDjAMBgNVBAcMBUJveWRzMRMwEQYDVQQKDApEcmFqZXIgTExDMRkwFwYDVQQDDBBldHQuaGVhbHRoaXQuZ292MR8wHQYJKoZIhvcNAQkBFhBldHQuaGVhbHRoaXQuZ292MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxaA2MIuaqpvP2Id85KIhUVA6zlj+CgZh/3prgJ1q4leP3T5F1tSSgrQ/WYTFglEwN7FJx4yJ324NaKncaMPDBIg3IUgC3Q5nrPUbIJAUgM5+67pXnGgt6s9bQelEsTdbyA/JlLC7Hsv184mqo0yrueC9NJEea4/yTV51G9S4jLjnKhr0XUTw0Fb/PFNL9ZwaEdFgQfUaE1maleazKGDyLLuEGvpXsRNs1Ju/kdHkOUVLf741Cq8qLlqOKN2v5jQkUdFUKHbYIF5KXt4ToV9mvxTaz6Mps1UbS+a73Xr+VqmBqmEQnXA5DZ7ucikzv9DLokDwtmPzhdqye2msgDpw0QIDAQABo4IBGjCCARYwCQYDVR0TBAIwADAbBgNVHREEFDASghBldHQuaGVhbHRoaXQuZ292MB0GA1UdDgQWBBQ6E22jc99mm+WraUj93IvQcw6JHDAfBgNVHSMEGDAWgBRfW20fzencvG+Attm1rcvQV+3rOTALBgNVHQ8EBAMCBaAwSQYDVR0fBEIwQDA+oDygOoY4aHR0cDovL2NhLmRpcmVjdGNhLm9yZy9jcmwvaW50ZXJtZWRpYXRlLmhlYWx0aGl0Lmdvdi5jcmwwVAYIKwYBBQUHAQEESDBGMEQGCCsGAQUFBzAChjhodHRwOi8vY2EuZGlyZWN0Y2Eub3JnL2FpYS9pbnRlcm1lZGlhdGUuaGVhbHRoaXQuZ292LmRlcjANBgkqhkiG9w0BAQsFAAOCAQEAhCASLubdxWp+XzXO4a8zMgWOMpjft+ilIy2ROVKOKslbB7lKx0NR7chrTPxCmK+YTL2ttLaTpOniw/vTGrZgeFPyXzJCNtpnx8fFipPE18OAlKMc2nyy7RfUscf28UAEmFo2cEJfpsZjyynkBsTnQ5rQVNgM7TbXXfboxwWwhg4HnWIcmlTs2YM1a9v+idK6LSfX9y/Nvhf9pl0DQflc9ym4z/XCq87erCce+11kxH1+36N6rRqeiHVBYnoYIGMH690r4cgE8cW5B4eK7kaD3iCbmpChO0gZSa5Lex49WLXeFfM+ukd9y3AB00KMZcsUV5bCgwShH053ZQa+FMON8w==',
    certificate_type: 'PKIX',
    key_tag: 0,
    name: 'ett.healthit.gov',
    ttl: 19045,
  },
]
```

This mirrors output from <https://github.com/rthalley/dnspython>.

### `tangerine.resolveTlsa(hostname[, options, abortController]))`

This method was added for DANE and TLSA support.  See this [excellent article](https://www.mailhardener.com/kb/dane), [index.js](https://github.com/forwardemail/nodejs-dns-over-https-tangerine/blob/main/index.js), and <https://github.com/nodejs/node/issues/39569> for more insight.

This function returns a Promise that resolves with an Array with parsed values from results:

```js
[
  {
    cert: Buffer @Uint8Array [
      e1ae9c3d e848ece1 ba72e0d9 91ae4d0d 9ec547c6 bad1ddda b9d6beb0 a7e0e0d8
    ],
    mtype: 1,
    name: 'proloprod.mail._dane.internet.nl',
    selector: 1,
    ttl: 622,
    usage: 2,
  },
  {
    cert: Buffer @Uint8Array [
      d6fea64d 4e68caea b7cbb2e0 f905d7f3 ca3308b1 2fd88c5b 469f08ad 7e05c7c7
    ],
    mtype: 1,
    name: 'proloprod.mail._dane.internet.nl',
    selector: 1,
    ttl: 622,
    usage: 3,
  },
]
```

This mirrors output from <https://github.com/rthalley/dnspython>.

### `tangerine.reverse(ip[, abortController, purgeCache])`

### `tangerine.setDefaultResultOrder(order)`

### `tangerine.setServers(servers)`

### `tangerine.spoofPacket(hostname, rrtype, answers[, json, expires = 30000])`

This method is useful for writing tests to spoof DNS packets in-memory.

The `rrtype` must be either `"TXT"` or `"MX"`, and `answers` must be an Array of DNS resource record answers.

If you pass `json` as `true`, then value returned will be converted to JSON via `JSON.stringify`.

The last argument `expires` can either be a `Date` or `Number`.  This is the value used for calculating the DNS packet expiration.  If it is a `Number`, then the `expires` value will be `Date.now() + expires`.  The default value is `30000`, which means it will expire in 30 seconds.

For example, if you want to spoof TXT and MX records:

```js
const Redis = require('ioredis-mock');
const Tangerine = require('tangerine');
const ip = require('ip');

const cache = new Redis();
const tangerine = new Tangerine({ cache });

const obj = {};

obj['txt:forwardmail.net'] = tangerine.spoofPacket('forwardmail.net', 'TXT', [
  `v=spf1 ip4:${ip.address()} -all`
]);

obj['mx:forwardemail.net'] = tangerine.spoofPacket('forwardemail.net', 'MX', [
  { exchange: 'mx1.forwardemail.net', preference: 0 },
  { exchange: 'mx2.forwardemail.net', preference: 0 }
]);

await cache.mset(obj);

//
// NOTE: spoofed values are used below (this means no DNS query performed)
//

const txt = await tangerine.resolveTxt('forwardemail.net');
console.log('txt', txt);

const mx = await tangerine.resolveMx('forwardemail.net');
console.log('mx', mx);
```

**Pull requests are welcome to add support for other `rrtype` values for this method.**


## Options

Similar to the `options` argument from `new dns.promises.Resolver(options)` invocation – :tangerine: Tangerine also has its own options with default `dns` behavior mirrored. See [index.js](https://github.com/forwardemail/nodejs-dns-over-https-tangerine/blob/main/index.js) for more insight into how these options work.

| Property                  | Type                                                                          | Default Value                                                                                                                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `timeout`                 | `Number`                                                                      | `5000`                                                                                                                                      | Number of milliseconds for requests to timeout.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `tries`                   | `Number`                                                                      | `4`                                                                                                                                         | Number of tries per `server` in `servers` to attempt.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `servers`                 | `Set` or `Array`                                                              | `new Set(['1.1.1.1', '1.0.0.1'])`                                                                                                           | A Set or Array of [RFC 5952](https://tools.ietf.org/html/rfc5952#section-6) formatted addresses for DNS queries (matches default Node.js dns module behavior).  Duplicates will be removed as this is converted to a `Set` internally.  Defaults to Cloudflare's of `1.1.1.1` and `1.0.0.1`.  If an `Array` is passed, then it will be converted to a `Set`.                                                                                                            |
| `requestOptions`          | `Object`                                                                      | Defaults to an Object with `requestOptions.method` and `requestOptions.headers` properties and values below                                 | Default options to pass to [undici](https://github.com/nodejs/undici) (or your custom HTTP library function passed as `request`).                                                                                                                                                                                                                                                                                                                                       |
| `requestOptions.method`   | `String`                                                                      | Defaults to `"GET"` (must be either `"GET"` or `"POST"`, case-insensitive depending on library you use).                                    | Default HTTP method to use for DNS over HTTP ("DoH") requests.                                                                                                                                                                                                                                                                                                                                                                                                          |
| `requestOptions.headers`  | `Object`                                                                      | Defaults to `{ 'content-type': 'application/dns-message', 'user-agent': pkg.name + "/" + pkg.version, accept: 'application/dns-message' }`. | Default HTTP headers to use for DNS over HTTP ("DoH") requests.                                                                                                                                                                                                                                                                                                                                                                                                         |
| `protocol`                | `String`                                                                      | Defaults to `"https"`.                                                                                                                      | Default HTTP protocol to use for DNS over HTTPS ("DoH") requests.                                                                                                                                                                                                                                                                                                                                                                                                       |
| `dnsOrder`                | `String`                                                                      | Defaults to `"verbatim"` for Node.js v18.0.0+ and `"ipv4first"` for older versions.                                                         | Sets the default result order of `lookup` invocations (see [dns.setDefaultResultOrder](https://nodejs.org/api/dns.html#dnssetdefaultresultorderorder) for more insight).                                                                                                                                                                                                                                                                                                |
| `logger`                  | `Object`                                                                      | `false`                                                                                                                                     | This is the default logger.  We recommend using [Cabin](https://github.com/cabinjs) instead of using `console` as your default logger.  Set this value to `false` to disable logging entirely (uses noop function).                                                                                                                                                                                                                                                     |
| `id`                      | `Number` or `Function`                                                        | `0`                                                                                                                                         | Default `id` to be passed for DNS packet creation.  This could alternatively be a synchronous or asynchronous function that returns a `Number` (e.g. `id: () => Tangerine.getRandomInt(1, 65534)`).                                                                                                                                                                                                                                                                     |
| `concurrency`             | `Number`                                                                      | `os.cpus().length`                                                                                                                          | Default concurrency to use for `resolveAny` lookup via [p-map](https://github.com/sindresorhus/p-map).  The default value is the number of CPU's available to the system using the Node.js `os` module [os.cpus()](https://nodejs.org/api/os.html#oscpus) method.                                                                                                                                                                                                       |
| `ipv4`                    | `String`                                                                      | `"0.0.0.0"`                                                                                                                                 | Default IPv4 address to use for HTTP agent `localAddress` if DNS `server` was an IPv4 address.                                                                                                                                                                                                                                                                                                                                                                          |
| `ipv6`                    | `String`                                                                      | `"::0"`                                                                                                                                     | Default IPv6 address to use for HTTP agent `localAddress` if DNS `server` was an IPv6 address.                                                                                                                                                                                                                                                                                                                                                                          |
| `ipv4Port`                | `Number`                                                                      | `undefined`                                                                                                                                 | Default port to use for HTTP agent `localPort` if DNS `server` was an IPv4 address.                                                                                                                                                                                                                                                                                                                                                                                     |
| `ipv6Port`                | `Number`                                                                      | `undefined`                                                                                                                                 | Default port to use for HTTP agent `localPort` if DNS `server` was an IPv6 address.                                                                                                                                                                                                                                                                                                                                                                                     |
| `cache`                   | `Map`, `Boolean`, or custom cache implementation with `get` and `set` methods | `new Map()`                                                                                                                                 | Set this to `false` in order to disable caching. By default or if you pass `cache: true`, it will use a new `Map` instance for caching.  See [Cache](#cache) documentation and the options `defaultTTLSeconds`, `maxTTLSeconds`, and `setCacheArgs` below.                                                                                                                                                                                                              |
| `defaultTTLSeconds`       | `Number` (seconds)                                                            | `300`                                                                                                                                       | The default number of seconds to use for storing results in cache (defaults to [Cloudflare's recommendation](https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/) of 300 seconds – 5 minutes).                                                                                                                                                                                                                                                      |
| `maxTTLSeconds`           | `Number` (seconds)                                                            | `86400`                                                                                                                                     | The maximum number of seconds to use for storing results in cache (defaults to [Cloudflare's recommendation](https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/) of 86,400 seconds – 24 hours – 1 day).                                                                                                                                                                                                                                            |
| `setCacheArgs`            | `Function`                                                                    | `(key, result) => []`                                                                                                                       | This is a helper function used for cache store providers such as [ioredis](https://github.com/luin/ioredis) or [lru-cache](https://github.com/isaacs/node-lru-cache) which support more than two arguments to `cache.set()` function.  See [Cache](#cache) documentation below for more insight and examples into how this works.  You may want to set this to something such as `(key, result) => [ 'PX', Math.round(result.ttl * 1000) ]` if you are using `ioredis`. |
| `returnHTTPErrors`        | `Boolean`                                                                     | `false`                                                                                                                                     | Whether to return HTTP errors instead of mapping them to corresponding DNS errors.                                                                                                                                                                                                                                                                                                                                                                                      |
| `smartRotate`             | `Boolean`                                                                     | `true`                                                                                                                                      | Whether to do smart server rotation if servers fail.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `defaultHTTPErrorMessage` | `String`                                                                      | `"Unsuccessful HTTP response"`                                                                                                              | Default fallback message if `statusCode` returned from HTTP request was not found in [http.STATUS_CODES](https://nodejs.org/api/http.html#httpstatus_codes).                                                                                                                                                                                                                                                                                                            |
| `parallelResolution`      | `Boolean`                                                                     | `false`                                                                                                                                     | Enable parallel resolution for querying DNS servers.                                                                                                                                                                                                                                                                                                                                                                                                                    |


## Cache

:tangerine: Tangerine supports custom cache implementations, such as with [ioredis](https://github.com/luin/ioredis) or any other cache store that has a Map-like implementation with `set(key, value)` and `get(key)` methods.  If your cache implementation allows a third argument to `set()`, such as `set(key, value, ttl)` or `set(key, value, { maxAge })`, then you must set the `setCacheArgs` option respectively (see below examples).  A third argument with TTL argument support is optional as it is already built-in to :tangerine: Tangerine out of the box (cached results store their TTL and expiration time on the objects themselves – view source code for insight).

```sh
npm install tangerine undici ioredis
```

```js
// app.js

const Redis = require('ioredis');
const Tangerine = require('tangerine');

// <https://github.com/luin/ioredis/issues/1179>
Redis.Command.setArgumentTransformer('set', (args) => {
  if (typeof args[1] === 'object') args[1] = JSON.stringify(args[1]);
  return args;
});

Redis.Command.setReplyTransformer('get', (value) => {
  if (value && typeof value === 'string') {
    try {
      value = JSON.parse(value);
    } catch {}
  }

  return value;
});

const cache = new Redis();
const tangerine = new Tangerine({
  cache,
  setCacheArgs(key, result) {
    return ['PX', Math.round(result.ttl * 1000)];
  }
});

(async () => {
  console.time('without cache');
  await tangerine.resolve('forwardemail.net'); // <-- cached
  console.timeEnd('without cache');

  console.time('with cache');
  await tangerine.resolve('forwardemail.net'); // <-- uses cached value
  console.timeEnd('with cache');
})();
```

```sh
❯ node app
without cache: 98.25ms
with cache: 0.091ms
```

You can also force the cache to be purged and reset to a new value:

```js
await tangerine.resolve('forwardemail.net'); // cached
await tangerine.resolve('forwardemail.net'); // uses cached value
await tangerine.resolve('forwardemail.net'); // uses cached value
await tangerine.resolve('forwardemail.net', { purgeCache: true }); // re-cached
await tangerine.resolve('forwardemail.net'); // uses cached value
await tangerine.resolve('forwardemail.net'); // uses cached value
```

This purge cache feature is useful for DNS records that have recently changed and have had their caches purged at the relevant DNS provider (e.g. [Cloudflare's Purge Cache tool](https://1.1.1.1/purge-cache/)).


## Compatibility

> \[!NOTE]
> **Node.js v24+ DNS Record Type Property**
>
> Starting with Node.js v24, the native DNS resolver adds a `type` property to certain DNS record objects (MX, CAA, SRV, SOA, and NAPTR records). Tangerine automatically includes this property when running on Node.js v24+ to maintain 1:1 compatibility with the native `dns` module. For example:
>
> ```js
> // Node.js v22 and earlier
> { exchange: 'smtp.google.com', priority: 10 }
>
> // Node.js v24+
> { exchange: 'smtp.google.com', priority: 10, type: 'MX' }
> ```

The only known compatibility issue is for locally running DNS servers that have wildcard DNS matching.

If you are using `dnsmasq` with a wildcard match on "localhost" to "127.0.0.1", then the results may vary.  For example, if your `dnsmasq` configuration has `address=/localhost/127.0.0.1`, then any match of `localhost` will resolve to `127.0.0.1`.  This means that `dns.promises.lookup('foo.localhost')` will return `127.0.0.1` – however with :tangerine: Tangerine it will not return a value.

The reason is because :tangerine: Tangerine only looks at either `/etc/hosts` (macOS/Linux) and `C:/Windows/System32/drivers/etc/hosts` (Windows).  It does not lookup BIND, dnsmasq, or other configurations running locally.  We would welcome a PR to resolve this (see `isCI` usage in test folder) – however it is a non-issue, as the workaround is to simply append a new line to the hostfile of `127.0.0.1 foo.localhost`.


## Debugging

If you run into issues while using :tangerine: Tangerine, then these recommendations may help:

* Set `NODE_DEBUG=tangerine` environment variable flag when you start your app:

  ```sh
  NODE_DEBUG=tangerine node app.js
  ```

* Pass a verbose logger as the `logger` option, e.g. `logger: console` (see [Options](#options) above).

* Assuming you are not allergic, try eating a [nutritious](https://en.wikipedia.org/wiki/Tangerine#Nutrition) :tangerine: tangerine.


## Benchmarks

Contributors can run benchmarks locally by cloning the repository, installing dependencies, and running the benchmarks script:

```sh
git clone https://github.com/forwardemail/nodejs-dns-over-https-tangerine.git
cd tangerine
npm install
npm run benchmarks
```

You can also specify optional custom environment variables to test against real-world or locally running servers (instead of using mocked in-memory servers) for the [HTTP Library Benchmarks](#http-library-benchmarks):

```sh
BENCHMARK_PROTOCOL="http" BENCHMARK_HOST="127.0.0.1" BENCHMARK_PORT="4000" BENCHMARK_PATH="/v1/test" node benchmarks/http
```

### Tangerine Benchmarks

We have written extensive benchmarks to show that :tangerine: Tangerine is as fast as the native Node.js DNS module (with the exception of the `lookup` command).  Note that performance is opinionated – since rate limiting plays a factor dependent on the DNS servers you are using and since caching is most likely going to takeover.

---

<!-- BENCHMARK_RESULTS_START -->

#### Latest Automated Benchmark Results

**Last Updated:** 2027-01-01

| Node Version        | Platform | Arch | Timestamp    |
| ------------------- | -------- | ---- | ------------ |
| v18.20.8            | linux    | x64  | Jan 1, 2027  |
| v20.19.6            | linux    | x64  | Jan 22, 2026 |
| v20.20.0            | linux    | x64  | Feb 25, 2026 |
| v20.20.1            | linux    | x64  | Mar 17, 2026 |
| v20.20.2            | linux    | x64  | Nov 30, 2026 |
| v22.21.1            | linux    | x64  | Dec 21, 2025 |
| v22.22.0            | linux    | x64  | Jan 23, 2026 |
| v22.22.1            | linux    | x64  | Mar 16, 2026 |
| v22.22.2            | linux    | x64  | Apr 28, 2026 |
| v22.22.3            | linux    | x64  | Jun 9, 2026  |
| v22.23.0            | linux    | x64  | Jun 26, 2026 |
| v22.23.1            | linux    | x64  | Jul 3, 2026  |
| v22.23.2            | linux    | x64  | Sep 30, 2026 |
| v22.23.3            | linux    | x64  | Oct 28, 2026 |
| v22.23.4            | linux    | x64  | Nov 20, 2026 |
| v22.23.5            | linux    | x64  | Dec 15, 2026 |
| v22.24.0            | linux    | x64  | Dec 17, 2026 |
| v24.12.0            | linux    | x64  | Dec 21, 2025 |
| v24.13.0            | linux    | x64  | Feb 19, 2026 |
| v24.13.1            | linux    | x64  | Mar 4, 2026  |
| v24.14.0            | linux    | x64  | Mar 27, 2026 |
| v24.14.1            | linux    | x64  | May 15, 2026 |
| v24.15.0            | linux    | x64  | May 28, 2026 |
| v24.16.0            | linux    | x64  | May 27, 2026 |
| v24.17.0            | linux    | x64  | Jun 25, 2026 |
| v24.18.0            | linux    | x64  | Aug 11, 2026 |
| v24.19.0            | linux    | x64  | Sep 4, 2026  |
| v24.20.0            | linux    | x64  | Sep 5, 2026  |
| v24.21.0            | linux    | x64  | Sep 24, 2026 |
| v24.22.0            | linux    | x64  | Oct 22, 2026 |
| v24.22.1            | linux    | x64  | Oct 28, 2026 |
| v24.22.2            | linux    | x64  | Nov 6, 2026  |
| v24.22.3            | linux    | x64  | Nov 21, 2026 |
| v24.23.0            | linux    | x64  | Dec 10, 2026 |
| v24.24.0            | linux    | x64  | Dec 17, 2026 |
| v25.2.1             | linux    | x64  | Dec 21, 2025 |
| v25.3.0             | linux    | x64  | Jan 14, 2026 |
| v25.4.0             | linux    | x64  | Jan 20, 2026 |
| v25.5.0             | linux    | x64  | Jan 27, 2026 |
| v25.6.0             | linux    | x64  | Feb 4, 2026  |
| v25.6.1             | linux    | x64  | Feb 11, 2026 |
| v25.7.0             | linux    | x64  | Feb 25, 2026 |
| v25.8.0             | linux    | x64  | Mar 4, 2026  |
| v25.8.1             | linux    | x64  | Mar 13, 2026 |
| v25.8.2             | linux    | x64  | Mar 25, 2026 |
| v25.9.0             | linux    | x64  | May 5, 2026  |
| v26.0.0             | linux    | x64  | May 7, 2026  |
| v26.1.0             | linux    | x64  | May 14, 2026 |
| v26.10.0            | linux    | x64  | Sep 23, 2026 |
| v26.11.1            | linux    | x64  | Oct 8, 2026  |
| v26.12.0            | linux    | x64  | Oct 21, 2026 |
| v26.12.1            | linux    | x64  | Oct 22, 2026 |
| v26.13.0            | linux    | x64  | Oct 29, 2026 |
| v26.2.0             | linux    | x64  | May 21, 2026 |
| v26.3.0             | linux    | x64  | Jun 2, 2026  |
| v26.3.1             | linux    | x64  | Jun 19, 2026 |
| v26.4.0             | linux    | x64  | Jun 25, 2026 |
| v26.5.0             | linux    | x64  | Jul 9, 2026  |
| v26.5.1             | linux    | x64  | Jul 30, 2026 |
| v26.6.0             | linux    | x64  | Aug 4, 2026  |
| v26.7.0             | linux    | x64  | Aug 6, 2026  |
| v26.8.1             | linux    | x64  | Aug 27, 2026 |
| v26.8.2             | linux    | x64  | Sep 10, 2026 |
| v26.9.0             | linux    | x64  | Sep 17, 2026 |
| v27.0.0-alpha.0.0.0 | linux    | x64  | Oct 30, 2026 |
| v27.0.0-alpha.0.1.0 | linux    | x64  | Nov 13, 2026 |
| v27.0.0-alpha.0.1.1 | linux    | x64  | Nov 23, 2026 |
| v27.0.0-alpha.0.2.0 | linux    | x64  | Nov 26, 2026 |
| v27.0.0-alpha.0.3.0 | linux    | x64  | Dec 16, 2026 |
| v27.0.0-alpha.0.4.0 | linux    | x64  | Dec 23, 2026 |
| v27.0.0-alpha.0.5.0 | linux    | x64  | Dec 30, 2026 |
| v27.0.0-alpha.0.6.0 | linux    | x64  | Dec 31, 2026 |

<details>
<summary>Click to expand detailed benchmark results</summary>

##### Node.js v18.20.8

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,218 ops/sec ±195.52% (92 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 129 ops/sec ±2.64% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 490,764 ops/sec ±0.15% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 127 ops/sec ±1.01% (87 runs sampled)
dns.promises.lookup with caching using Cloudflare x 14,992,473 ops/sec ±0.27% (91 runs sampled)
dns.promises.lookup without caching using Cloudflare x 6,498 ops/sec ±0.99% (82 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,262 ops/sec ±195.87% (92 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 134 ops/sec ±9.33% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,823,259 ops/sec ±0.17% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 126 ops/sec ±9.56% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,814,731 ops/sec ±0.15% (91 runs sampled)
tangerine.resolve POST without caching using Google x 117 ops/sec ±0.72% (81 runs sampled)
tangerine.resolve GET with caching using Google x 1,831,046 ops/sec ±0.20% (91 runs sampled)
tangerine.resolve GET without caching using Google x 120 ops/sec ±0.86% (82 runs sampled)
resolver.resolve with caching using Cloudflare x 12,100,658 ops/sec ±0.29% (90 runs sampled)
resolver.resolve without caching using Cloudflare x 134 ops/sec ±0.98% (81 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare, tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 972 ops/sec ±195.61% (90 runs sampled)
tangerine.reverse GET without caching x 133 ops/sec ±0.63% (90 runs sampled)
resolver.reverse with caching x 13,008,921 ops/sec ±0.29% (91 runs sampled)
resolver.reverse without caching x 138 ops/sec ±1.38% (83 runs sampled)
dns.promises.reverse with caching x 12,863,518 ops/sec ±0.35% (89 runs sampled)
dns.promises.reverse without caching x 140 ops/sec ±0.51% (84 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v20.19.6

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 820 ops/sec ±195.45% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 212 ops/sec ±2.98% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 290,812 ops/sec ±0.74% (88 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 260 ops/sec ±2.00% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 8,961,323 ops/sec ±0.78% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,143 ops/sec ±0.57% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,034 ops/sec ±195.81% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 221 ops/sec ±1.83% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,044,036 ops/sec ±0.36% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 272 ops/sec ±1.57% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,035,748 ops/sec ±0.31% (89 runs sampled)
tangerine.resolve POST without caching using Google x 236 ops/sec ±0.93% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,027,998 ops/sec ±0.25% (89 runs sampled)
tangerine.resolve GET without caching using Google x 230 ops/sec ±1.04% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 7,717,855 ops/sec ±0.67% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 24.10 ops/sec ±180.34% (37 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v20.20.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 732 ops/sec ±195.51% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 117 ops/sec ±1.61% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 299,941 ops/sec ±1.15% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 117 ops/sec ±1.43% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,383 ops/sec ±195.97% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,374 ops/sec ±0.56% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 974 ops/sec ±195.82% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 130 ops/sec ±1.30% (87 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,049,956 ops/sec ±1.53% (85 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 117 ops/sec ±1.79% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,019,993 ops/sec ±0.48% (88 runs sampled)
tangerine.resolve POST without caching using Google x 106 ops/sec ±4.78% (83 runs sampled)
tangerine.resolve GET with caching using Google x 1,030,533 ops/sec ±0.28% (89 runs sampled)
tangerine.resolve GET without caching using Google x 123 ops/sec ±0.59% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 7,658,904 ops/sec ±0.60% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 13.28 ops/sec ±201.81% (11 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 991 ops/sec ±195.36% (87 runs sampled)
tangerine.reverse GET without caching x 129 ops/sec ±0.76% (86 runs sampled)
resolver.reverse with caching x 0.10 ops/sec ±0.01% (5 runs sampled)
resolver.reverse without caching x 2.80 ops/sec ±112.00% (74 runs sampled)
dns.promises.reverse with caching x 7,904,185 ops/sec ±0.60% (85 runs sampled)
dns.promises.reverse without caching x 8.68 ops/sec ±202.85% (14 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v20.20.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 647 ops/sec ±195.60% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 85.37 ops/sec ±1.32% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 299,408 ops/sec ±0.30% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 84.36 ops/sec ±1.56% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,528,870 ops/sec ±0.34% (89 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,289 ops/sec ±0.48% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 642 ops/sec ±195.88% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 86.20 ops/sec ±1.48% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,040,270 ops/sec ±0.30% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 82.72 ops/sec ±4.58% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,029,499 ops/sec ±0.31% (89 runs sampled)
tangerine.resolve POST without caching using Google x 129 ops/sec ±10.97% (74 runs sampled)
tangerine.resolve GET with caching using Google x 1,041,192 ops/sec ±0.29% (90 runs sampled)
tangerine.resolve GET without caching using Google x 193 ops/sec ±0.63% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 7,946,359 ops/sec ±0.43% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 102 ops/sec ±0.78% (80 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 670 ops/sec ±195.55% (87 runs sampled)
tangerine.reverse GET without caching x 89.36 ops/sec ±0.83% (84 runs sampled)
resolver.reverse with caching x 8,396,892 ops/sec ±0.36% (89 runs sampled)
resolver.reverse without caching x 6.77 ops/sec ±191.01% (29 runs sampled)
dns.promises.reverse with caching x 7,860,440 ops/sec ±0.91% (84 runs sampled)
dns.promises.reverse without caching x 0.06 ops/sec ±143.76% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v20.20.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 743 ops/sec ±195.53% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 229 ops/sec ±2.25% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 299,039 ops/sec ±0.89% (88 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 244 ops/sec ±1.86% (78 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,188,685 ops/sec ±0.64% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,243 ops/sec ±0.46% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 776 ops/sec ±195.86% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 206 ops/sec ±4.87% (70 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,038,266 ops/sec ±0.37% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 290 ops/sec ±2.45% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,047,561 ops/sec ±0.45% (89 runs sampled)
tangerine.resolve POST without caching using Google x 435 ops/sec ±1.45% (82 runs sampled)
tangerine.resolve GET with caching using Google x 1,031,033 ops/sec ±1.27% (89 runs sampled)
tangerine.resolve GET without caching using Google x 405 ops/sec ±2.45% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 7.89 ops/sec ±196.00% (79 runs sampled)
resolver.resolve without caching using Cloudflare x 0.10 ops/sec ±0.01% (5 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 973 ops/sec ±195.42% (88 runs sampled)
tangerine.reverse GET without caching x 231 ops/sec ±1.51% (83 runs sampled)
resolver.reverse with caching x 2.23 ops/sec ±99.12% (78 runs sampled)
resolver.reverse without caching x 0.53 ops/sec ±45.29% (5 runs sampled)
dns.promises.reverse with caching x 7,859,876 ops/sec ±1.19% (84 runs sampled)
dns.promises.reverse without caching x 0.06 ops/sec ±79.15% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v22.21.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 330,006 ops/sec ±7.57% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 287 ops/sec ±1.96% (84 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 324,567 ops/sec ±0.28% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 311 ops/sec ±2.03% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,729,406 ops/sec ±0.59% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,169 ops/sec ±0.81% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,150,690 ops/sec ±0.43% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 284 ops/sec ±1.36% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,123,967 ops/sec ±0.24% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 335 ops/sec ±1.95% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,125,905 ops/sec ±0.21% (89 runs sampled)
tangerine.resolve POST without caching using Google x 318 ops/sec ±11.57% (77 runs sampled)
tangerine.resolve GET with caching using Google x 1,128,787 ops/sec ±0.22% (89 runs sampled)
tangerine.resolve GET without caching using Google x 462 ops/sec ±5.05% (80 runs sampled)
resolver.resolve with caching using Cloudflare x 8,204,435 ops/sec ±0.57% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 55.98 ops/sec ±172.36% (78 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v22.22.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,163 ops/sec ±195.31% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 54.38 ops/sec ±5.55% (88 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 313,634 ops/sec ±0.27% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 55.58 ops/sec ±6.39% (71 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,649,217 ops/sec ±0.65% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,178 ops/sec ±0.70% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,186 ops/sec ±195.79% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 55.82 ops/sec ±5.02% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,099,153 ops/sec ±0.22% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 59.25 ops/sec ±5.73% (73 runs sampled)
tangerine.resolve POST with caching using Google x 1,095 ops/sec ±195.81% (88 runs sampled)
tangerine.resolve POST without caching using Google x 60.23 ops/sec ±10.05% (80 runs sampled)
tangerine.resolve GET with caching using Google x 1,107,393 ops/sec ±0.67% (90 runs sampled)
tangerine.resolve GET without caching using Google x 54.10 ops/sec ±10.64% (74 runs sampled)
resolver.resolve with caching using Cloudflare x 8,395,785 ops/sec ±0.65% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 67.84 ops/sec ±0.83% (80 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,114 ops/sec ±195.34% (89 runs sampled)
tangerine.reverse GET without caching x 55.88 ops/sec ±4.70% (89 runs sampled)
resolver.reverse with caching x 8,531,724 ops/sec ±0.82% (84 runs sampled)
resolver.reverse without caching x 68.04 ops/sec ±0.73% (81 runs sampled)
dns.promises.reverse with caching x 8,533,071 ops/sec ±0.84% (81 runs sampled)
dns.promises.reverse without caching x 67.08 ops/sec ±0.82% (79 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v22.22.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 311,755 ops/sec ±9.01% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 293 ops/sec ±2.43% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 316,268 ops/sec ±0.28% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 295 ops/sec ±2.00% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,172,388 ops/sec ±0.60% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,173 ops/sec ±0.48% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,127,927 ops/sec ±0.51% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 322 ops/sec ±1.42% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,111,517 ops/sec ±0.24% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 398 ops/sec ±1.14% (86 runs sampled)
tangerine.resolve POST with caching using Google x 1,103,564 ops/sec ±0.38% (89 runs sampled)
tangerine.resolve POST without caching using Google x 351 ops/sec ±14.90% (68 runs sampled)
tangerine.resolve GET with caching using Google x 1,116,258 ops/sec ±0.54% (90 runs sampled)
tangerine.resolve GET without caching using Google x 345 ops/sec ±7.23% (70 runs sampled)
resolver.resolve with caching using Cloudflare x 8,008,638 ops/sec ±0.81% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 35.09 ops/sec ±180.94% (79 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 333,598 ops/sec ±9.10% (89 runs sampled)
tangerine.reverse GET without caching x 301 ops/sec ±1.26% (80 runs sampled)
resolver.reverse with caching x 17.18 ops/sec ±196.00% (86 runs sampled)
resolver.reverse without caching x 0.11 ops/sec ±30.84% (5 runs sampled)
dns.promises.reverse with caching x 8,402,009 ops/sec ±0.56% (88 runs sampled)
dns.promises.reverse without caching x 0.08 ops/sec ±58.62% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v22.22.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 320,985 ops/sec ±2.08% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 238 ops/sec ±1.96% (80 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 302,143 ops/sec ±0.27% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 265 ops/sec ±2.62% (76 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,303 ops/sec ±195.97% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,332 ops/sec ±2.03% (82 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,178,658 ops/sec ±0.75% (87 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 268 ops/sec ±1.31% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,129,671 ops/sec ±0.99% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 241 ops/sec ±1.60% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,112,459 ops/sec ±0.29% (89 runs sampled)
tangerine.resolve POST without caching using Google x 260 ops/sec ±0.96% (88 runs sampled)
tangerine.resolve GET with caching using Google x 1,105,823 ops/sec ±0.22% (90 runs sampled)
tangerine.resolve GET without caching using Google x 251 ops/sec ±1.62% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 7,555,804 ops/sec ±0.72% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 15.29 ops/sec ±185.50% (44 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v22.22.3

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 318,813 ops/sec ±0.83% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 108 ops/sec ±2.65% (74 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 305,190 ops/sec ±0.22% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 136 ops/sec ±2.02% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,279 ops/sec ±195.97% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,512 ops/sec ±0.55% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,154,614 ops/sec ±0.80% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 134 ops/sec ±0.50% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,132,791 ops/sec ±0.21% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 133 ops/sec ±0.61% (89 runs sampled)
tangerine.resolve POST with caching using Google x 1,322 ops/sec ±195.77% (89 runs sampled)
tangerine.resolve POST without caching using Google x 109 ops/sec ±10.38% (76 runs sampled)
tangerine.resolve GET with caching using Google x 1,117,455 ops/sec ±0.21% (91 runs sampled)
tangerine.resolve GET without caching using Google x 125 ops/sec ±0.42% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 7,533,184 ops/sec ±1.17% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 7.94 ops/sec ±197.52% (19 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare, resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 342,961 ops/sec ±0.28% (89 runs sampled)
tangerine.reverse GET without caching x 131 ops/sec ±0.79% (88 runs sampled)
resolver.reverse with caching x 17.56 ops/sec ±196.00% (88 runs sampled)
resolver.reverse without caching x 0.26 ops/sec ±55.85% (5 runs sampled)
dns.promises.reverse with caching x 7,401,947 ops/sec ±1.07% (82 runs sampled)
dns.promises.reverse without caching x 37.84 ops/sec ±143.58% (81 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v22.23.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,310 ops/sec ±195.16% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 55.14 ops/sec ±4.78% (88 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 304,727 ops/sec ±0.33% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 59.61 ops/sec ±3.29% (73 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,125,245 ops/sec ±1.05% (80 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,274 ops/sec ±0.53% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,412 ops/sec ±195.74% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 69.51 ops/sec ±2.13% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,046,011 ops/sec ±2.61% (87 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 61.64 ops/sec ±1.41% (74 runs sampled)
tangerine.resolve POST with caching using Google x 1,335 ops/sec ±195.75% (88 runs sampled)
tangerine.resolve POST without caching using Google x 56.80 ops/sec ±10.24% (73 runs sampled)
tangerine.resolve GET with caching using Google x 1,051,078 ops/sec ±0.54% (89 runs sampled)
tangerine.resolve GET without caching using Google x 61.12 ops/sec ±8.37% (77 runs sampled)
resolver.resolve with caching using Cloudflare x 7,969,665 ops/sec ±0.39% (90 runs sampled)
resolver.resolve without caching using Cloudflare x 71.37 ops/sec ±1.43% (69 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,341 ops/sec ±195.18% (88 runs sampled)
tangerine.reverse GET without caching x 68.99 ops/sec ±2.20% (82 runs sampled)
resolver.reverse with caching x 8,137,248 ops/sec ±0.63% (86 runs sampled)
resolver.reverse without caching x 71.78 ops/sec ±1.45% (69 runs sampled)
dns.promises.reverse with caching x 8,156,075 ops/sec ±0.58% (87 runs sampled)
dns.promises.reverse without caching x 72.01 ops/sec ±1.42% (70 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v22.23.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,032 ops/sec ±195.37% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 44.56 ops/sec ±5.88% (74 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 301,243 ops/sec ±0.56% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 44.25 ops/sec ±5.52% (73 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,637 ops/sec ±195.97% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,232 ops/sec ±0.57% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,037 ops/sec ±195.80% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 46.75 ops/sec ±5.14% (77 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 998,394 ops/sec ±0.82% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 44.98 ops/sec ±5.07% (74 runs sampled)
tangerine.resolve POST with caching using Google x 791 ops/sec ±195.84% (89 runs sampled)
tangerine.resolve POST without caching using Google x 38.36 ops/sec ±12.59% (67 runs sampled)
tangerine.resolve GET with caching using Google x 1,012,868 ops/sec ±0.71% (90 runs sampled)
tangerine.resolve GET without caching using Google x 58.49 ops/sec ±7.55% (73 runs sampled)
resolver.resolve with caching using Cloudflare x 8,055,165 ops/sec ±0.64% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 53.50 ops/sec ±0.43% (83 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,033 ops/sec ±195.40% (88 runs sampled)
tangerine.reverse GET without caching x 46.93 ops/sec ±5.21% (77 runs sampled)
resolver.reverse with caching x 8,258,158 ops/sec ±0.71% (86 runs sampled)
resolver.reverse without caching x 54.13 ops/sec ±0.29% (84 runs sampled)
dns.promises.reverse with caching x 8,019,275 ops/sec ±0.80% (85 runs sampled)
dns.promises.reverse without caching x 54.07 ops/sec ±0.33% (84 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v22.23.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,599 ops/sec ±195.45% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 92.57 ops/sec ±1.29% (88 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 556,215 ops/sec ±1.79% (88 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 92.88 ops/sec ±1.16% (89 runs sampled)
dns.promises.lookup with caching using Cloudflare x 17,262,770 ops/sec ±1.45% (83 runs sampled)
dns.promises.lookup without caching using Cloudflare x 4,620 ops/sec ±2.42% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,476 ops/sec ±195.85% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 94.93 ops/sec ±3.83% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,978,737 ops/sec ±0.46% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 96.72 ops/sec ±3.60% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,974,777 ops/sec ±0.41% (90 runs sampled)
tangerine.resolve POST without caching using Google x 156 ops/sec ±8.50% (78 runs sampled)
tangerine.resolve GET with caching using Google x 1,990,470 ops/sec ±0.50% (89 runs sampled)
tangerine.resolve GET without caching using Google x 194 ops/sec ±3.76% (86 runs sampled)
resolver.resolve with caching using Cloudflare x 15,443,055 ops/sec ±0.70% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 73.19 ops/sec ±3.76% (72 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,165 ops/sec ±195.62% (92 runs sampled)
tangerine.reverse GET without caching x 95.01 ops/sec ±4.44% (80 runs sampled)
resolver.reverse with caching x 15,020,759 ops/sec ±1.95% (84 runs sampled)
resolver.reverse without caching x 80.07 ops/sec ±2.76% (66 runs sampled)
dns.promises.reverse with caching x 14,938,654 ops/sec ±1.75% (84 runs sampled)
dns.promises.reverse without caching x 79.62 ops/sec ±3.14% (66 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v22.23.3

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 319,454 ops/sec ±1.93% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 311 ops/sec ±1.68% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 305,888 ops/sec ±0.24% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 217 ops/sec ±2.12% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 8,820,224 ops/sec ±0.96% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,369 ops/sec ±0.69% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,106,151 ops/sec ±0.50% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 337 ops/sec ±1.54% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,073,245 ops/sec ±0.20% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 338 ops/sec ±1.95% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,072,309 ops/sec ±0.53% (89 runs sampled)
tangerine.resolve POST without caching using Google x 324 ops/sec ±6.44% (68 runs sampled)
tangerine.resolve GET with caching using Google x 1,056,165 ops/sec ±0.27% (88 runs sampled)
tangerine.resolve GET without caching using Google x 444 ops/sec ±1.75% (79 runs sampled)
resolver.resolve with caching using Cloudflare x 7,801,150 ops/sec ±0.64% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 4.60 ops/sec ±209.42% (17 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 336,021 ops/sec ±0.34% (87 runs sampled)
tangerine.reverse GET without caching x 325 ops/sec ±1.80% (82 runs sampled)
resolver.reverse with caching x 8.69 ops/sec ±196.00% (87 runs sampled)
resolver.reverse without caching x 18.42 ops/sec ±185.17% (65 runs sampled)
dns.promises.reverse with caching x 7,881,345 ops/sec ±0.90% (82 runs sampled)
dns.promises.reverse without caching x 1.22 ops/sec ±276.60% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching, dns.promises.reverse without caching
```

##### Node.js v22.23.4

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,352 ops/sec ±195.17% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 73.85 ops/sec ±2.91% (88 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 310,117 ops/sec ±0.47% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 76.31 ops/sec ±2.21% (89 runs sampled)
dns.promises.lookup with caching using Cloudflare x 8,776,912 ops/sec ±0.75% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,261 ops/sec ±0.55% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,466 ops/sec ±195.74% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 74.42 ops/sec ±2.46% (88 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,092,956 ops/sec ±0.24% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 83.71 ops/sec ±2.84% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,064,832 ops/sec ±0.34% (86 runs sampled)
tangerine.resolve POST without caching using Google x 80.48 ops/sec ±0.49% (77 runs sampled)
tangerine.resolve GET with caching using Google x 1,064,825 ops/sec ±0.29% (89 runs sampled)
tangerine.resolve GET without caching using Google x 74.17 ops/sec ±2.53% (88 runs sampled)
resolver.resolve with caching using Cloudflare x 8,014,254 ops/sec ±0.84% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 84.78 ops/sec ±1.11% (80 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare, tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,515 ops/sec ±195.10% (87 runs sampled)
tangerine.reverse GET without caching x 74.78 ops/sec ±2.46% (88 runs sampled)
resolver.reverse with caching x 8,334,704 ops/sec ±0.69% (88 runs sampled)
resolver.reverse without caching x 85.46 ops/sec ±1.29% (81 runs sampled)
dns.promises.reverse with caching x 8,346,795 ops/sec ±0.75% (85 runs sampled)
dns.promises.reverse without caching x 85.20 ops/sec ±1.19% (73 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v22.23.5

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 571,015 ops/sec ±0.31% (91 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 111 ops/sec ±12.32% (76 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 544,606 ops/sec ±0.71% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 114 ops/sec ±1.88% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 15,936,014 ops/sec ±0.53% (90 runs sampled)
dns.promises.lookup without caching using Cloudflare x 6,535 ops/sec ±0.80% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 2,030,789 ops/sec ±0.35% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 108 ops/sec ±2.59% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 2,004,575 ops/sec ±0.18% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 117 ops/sec ±2.32% (80 runs sampled)
tangerine.resolve POST with caching using Google x 2,021,329 ops/sec ±0.25% (91 runs sampled)
tangerine.resolve POST without caching using Google x 87.06 ops/sec ±3.70% (73 runs sampled)
tangerine.resolve GET with caching using Google x 1,998,697 ops/sec ±0.22% (90 runs sampled)
tangerine.resolve GET without caching using Google x 36.53 ops/sec ±91.83% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 12,790,822 ops/sec ±0.47% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 109 ops/sec ±39.12% (68 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 549,592 ops/sec ±8.66% (89 runs sampled)
tangerine.reverse GET without caching x 127 ops/sec ±0.64% (86 runs sampled)
resolver.reverse with caching x 12,550,398 ops/sec ±0.40% (86 runs sampled)
resolver.reverse without caching x 143 ops/sec ±0.95% (85 runs sampled)
dns.promises.reverse with caching x 12,369,796 ops/sec ±0.38% (83 runs sampled)
dns.promises.reverse without caching x 142 ops/sec ±1.05% (85 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v22.24.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,603 ops/sec ±195.03% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 125 ops/sec ±1.32% (84 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 307,657 ops/sec ±0.26% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 117 ops/sec ±2.43% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,438,915 ops/sec ±0.78% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,214 ops/sec ±0.82% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,104,799 ops/sec ±0.50% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 119 ops/sec ±0.80% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,056,556 ops/sec ±0.40% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 137 ops/sec ±1.12% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,041,996 ops/sec ±1.17% (89 runs sampled)
tangerine.resolve POST without caching using Google x 126 ops/sec ±0.85% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,053,820 ops/sec ±0.40% (89 runs sampled)
tangerine.resolve GET without caching using Google x 124 ops/sec ±0.37% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 8,146,667 ops/sec ±0.71% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 151 ops/sec ±0.80% (84 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,741 ops/sec ±194.99% (88 runs sampled)
tangerine.reverse GET without caching x 116 ops/sec ±1.26% (79 runs sampled)
resolver.reverse with caching x 8,322,469 ops/sec ±0.75% (81 runs sampled)
resolver.reverse without caching x 155 ops/sec ±0.78% (81 runs sampled)
dns.promises.reverse with caching x 8,390,132 ops/sec ±0.57% (88 runs sampled)
dns.promises.reverse without caching x 155 ops/sec ±0.91% (81 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v24.12.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,775 ops/sec ±194.98% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 295 ops/sec ±10.41% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 328,666 ops/sec ±0.25% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 318 ops/sec ±2.96% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,219,888 ops/sec ±0.98% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,280 ops/sec ±0.70% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,164,729 ops/sec ±0.27% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 316 ops/sec ±1.55% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,135,170 ops/sec ±0.25% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 355 ops/sec ±1.42% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,120,904 ops/sec ±0.27% (90 runs sampled)
tangerine.resolve POST without caching using Google x 427 ops/sec ±6.35% (78 runs sampled)
tangerine.resolve GET with caching using Google x 1,104,301 ops/sec ±0.50% (90 runs sampled)
tangerine.resolve GET without caching using Google x 418 ops/sec ±2.35% (79 runs sampled)
resolver.resolve with caching using Cloudflare x 8,667,172 ops/sec ±0.64% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 0.14 ops/sec ±85.32% (5 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v24.13.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 330,489 ops/sec ±1.61% (85 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 248 ops/sec ±1.98% (80 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 321,967 ops/sec ±0.26% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 224 ops/sec ±1.85% (76 runs sampled)
dns.promises.lookup with caching using Cloudflare x 734 ops/sec ±195.99% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,207 ops/sec ±0.51% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,158,368 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 246 ops/sec ±1.93% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,114,486 ops/sec ±0.29% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 252 ops/sec ±1.20% (85 runs sampled)
tangerine.resolve POST with caching using Google x 1,134,382 ops/sec ±0.24% (88 runs sampled)
tangerine.resolve POST without caching using Google x 168 ops/sec ±36.15% (70 runs sampled)
tangerine.resolve GET with caching using Google x 1,139,056 ops/sec ±0.61% (90 runs sampled)
tangerine.resolve GET without caching using Google x 297 ops/sec ±2.73% (75 runs sampled)
resolver.resolve with caching using Cloudflare x 8,289,380 ops/sec ±7.32% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 316 ops/sec ±1.92% (79 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 339,770 ops/sec ±0.42% (90 runs sampled)
tangerine.reverse GET without caching x 240 ops/sec ±2.18% (77 runs sampled)
resolver.reverse with caching x 8,523,002 ops/sec ±0.83% (87 runs sampled)
resolver.reverse without caching x 15.57 ops/sec ±194.42% (31 runs sampled)
dns.promises.reverse with caching x 8,765,472 ops/sec ±1.03% (82 runs sampled)
dns.promises.reverse without caching x 5.51 ops/sec ±179.54% (80 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.13.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 333,315 ops/sec ±1.61% (85 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 227 ops/sec ±1.93% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 320,901 ops/sec ±0.68% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 262 ops/sec ±2.60% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,104,926 ops/sec ±1.20% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,172 ops/sec ±0.39% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,155,993 ops/sec ±0.68% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 238 ops/sec ±1.44% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,130,246 ops/sec ±0.43% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 271 ops/sec ±1.13% (85 runs sampled)
tangerine.resolve POST with caching using Google x 534 ops/sec ±195.91% (89 runs sampled)
tangerine.resolve POST without caching using Google x 180 ops/sec ±23.75% (71 runs sampled)
tangerine.resolve GET with caching using Google x 1,127,220 ops/sec ±0.26% (91 runs sampled)
tangerine.resolve GET without caching using Google x 194 ops/sec ±16.84% (63 runs sampled)
resolver.resolve with caching using Cloudflare x 8,475,317 ops/sec ±0.93% (83 runs sampled)
resolver.resolve without caching using Cloudflare x 345 ops/sec ±1.00% (78 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 331,840 ops/sec ±0.57% (89 runs sampled)
tangerine.reverse GET without caching x 241 ops/sec ±1.30% (80 runs sampled)
resolver.reverse with caching x 8,769,670 ops/sec ±0.60% (87 runs sampled)
resolver.reverse without caching x 24.95 ops/sec ±193.07% (22 runs sampled)
dns.promises.reverse with caching x 8,895,968 ops/sec ±0.71% (88 runs sampled)
dns.promises.reverse without caching x 0.05 ops/sec ±112.55% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.14.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 318,590 ops/sec ±2.38% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 228 ops/sec ±1.43% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 310,547 ops/sec ±0.27% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 195 ops/sec ±1.51% (78 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,202 ops/sec ±195.98% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,275 ops/sec ±0.58% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,130,440 ops/sec ±0.52% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 247 ops/sec ±1.85% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,097,734 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 210 ops/sec ±1.43% (77 runs sampled)
tangerine.resolve POST with caching using Google x 1,099,627 ops/sec ±0.29% (89 runs sampled)
tangerine.resolve POST without caching using Google x 220 ops/sec ±8.59% (83 runs sampled)
tangerine.resolve GET with caching using Google x 1,104,100 ops/sec ±0.59% (89 runs sampled)
tangerine.resolve GET without caching using Google x 241 ops/sec ±0.80% (87 runs sampled)
resolver.resolve with caching using Cloudflare x 8,619,323 ops/sec ±1.01% (80 runs sampled)
resolver.resolve without caching using Cloudflare x 138 ops/sec ±51.92% (51 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare, resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 340,990 ops/sec ±0.57% (90 runs sampled)
tangerine.reverse GET without caching x 250 ops/sec ±1.68% (81 runs sampled)
resolver.reverse with caching x 8,391,423 ops/sec ±0.72% (85 runs sampled)
resolver.reverse without caching x 59.56 ops/sec ±156.50% (79 runs sampled)
dns.promises.reverse with caching x 8,335,688 ops/sec ±0.74% (85 runs sampled)
dns.promises.reverse without caching x 0.06 ops/sec ±153.49% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.14.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 318,734 ops/sec ±2.38% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 295 ops/sec ±1.12% (86 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 315,780 ops/sec ±1.46% (88 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 215 ops/sec ±1.27% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,618 ops/sec ±195.97% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,354 ops/sec ±0.42% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,130,181 ops/sec ±0.28% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 297 ops/sec ±0.72% (85 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,097,317 ops/sec ±0.70% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 296 ops/sec ±0.76% (86 runs sampled)
tangerine.resolve POST with caching using Google x 1,419 ops/sec ±195.75% (90 runs sampled)
tangerine.resolve POST without caching using Google x 240 ops/sec ±21.96% (72 runs sampled)
tangerine.resolve GET with caching using Google x 1,095,947 ops/sec ±0.54% (90 runs sampled)
tangerine.resolve GET without caching using Google x 251 ops/sec ±20.36% (77 runs sampled)
resolver.resolve with caching using Cloudflare x 8,542,201 ops/sec ±1.11% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 349 ops/sec ±0.87% (81 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 334,782 ops/sec ±0.70% (89 runs sampled)
tangerine.reverse GET without caching x 290 ops/sec ±0.98% (87 runs sampled)
resolver.reverse with caching x 8,942,728 ops/sec ±0.80% (83 runs sampled)
resolver.reverse without caching x 4.82 ops/sec ±204.50% (23 runs sampled)
dns.promises.reverse with caching x 7,781,110 ops/sec ±1.97% (78 runs sampled)
dns.promises.reverse without caching x 8.68 ops/sec ±173.23% (84 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.15.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 320,224 ops/sec ±1.29% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 277 ops/sec ±1.76% (80 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 304,208 ops/sec ±0.28% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 307 ops/sec ±2.10% (78 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,129 ops/sec ±195.98% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,493 ops/sec ±1.08% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,133,689 ops/sec ±3.77% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 276 ops/sec ±1.17% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,107,056 ops/sec ±0.69% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 320 ops/sec ±1.36% (84 runs sampled)
tangerine.resolve POST with caching using Google x 1,110,600 ops/sec ±0.89% (90 runs sampled)
tangerine.resolve POST without caching using Google x 230 ops/sec ±1.00% (86 runs sampled)
tangerine.resolve GET with caching using Google x 1,119,544 ops/sec ±0.36% (90 runs sampled)
tangerine.resolve GET without caching using Google x 248 ops/sec ±1.24% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 7,821,011 ops/sec ±0.64% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 14.16 ops/sec ±198.28% (25 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 324,847 ops/sec ±5.23% (90 runs sampled)
tangerine.reverse GET without caching x 291 ops/sec ±1.55% (80 runs sampled)
resolver.reverse with caching x 0.10 ops/sec ±0.01% (5 runs sampled)
resolver.reverse without caching x 0.14 ops/sec ±72.71% (5 runs sampled)
dns.promises.reverse with caching x 7,284,362 ops/sec ±1.05% (79 runs sampled)
dns.promises.reverse without caching x 18.55 ops/sec ±186.62% (67 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.16.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 319,947 ops/sec ±2.09% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 121 ops/sec ±1.36% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 307,615 ops/sec ±0.23% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 138 ops/sec ±0.97% (83 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,292 ops/sec ±195.97% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,506 ops/sec ±0.76% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,133,828 ops/sec ±4.62% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 124 ops/sec ±0.68% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,133,810 ops/sec ±1.31% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 132 ops/sec ±0.66% (85 runs sampled)
tangerine.resolve POST with caching using Google x 1,144,510 ops/sec ±0.92% (91 runs sampled)
tangerine.resolve POST without caching using Google x 128 ops/sec ±1.55% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,145,747 ops/sec ±0.28% (88 runs sampled)
tangerine.resolve GET without caching using Google x 125 ops/sec ±0.67% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 0.10 ops/sec ±0.01% (5 runs sampled)
resolver.resolve without caching using Cloudflare x 0.10 ops/sec ±0.01% (5 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 317,683 ops/sec ±0.61% (89 runs sampled)
tangerine.reverse GET without caching x 117 ops/sec ±0.80% (79 runs sampled)
resolver.reverse with caching x 8.20 ops/sec ±183.03% (88 runs sampled)
resolver.reverse without caching x 68.14 ops/sec ±109.88% (81 runs sampled)
dns.promises.reverse with caching x 8,141,062 ops/sec ±0.55% (89 runs sampled)
dns.promises.reverse without caching x 58.19 ops/sec ±122.71% (82 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.17.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 329,512 ops/sec ±0.47% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 115 ops/sec ±3.40% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 310,429 ops/sec ±1.06% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 126 ops/sec ±0.86% (85 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,146 ops/sec ±195.97% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,508 ops/sec ±0.63% (83 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,167,373 ops/sec ±0.78% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 126 ops/sec ±0.62% (85 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,137,181 ops/sec ±0.80% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 117 ops/sec ±0.66% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,119,318 ops/sec ±1.04% (90 runs sampled)
tangerine.resolve POST without caching using Google x 110 ops/sec ±0.70% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,085,398 ops/sec ±0.24% (91 runs sampled)
tangerine.resolve GET without caching using Google x 108 ops/sec ±0.65% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 3.85 ops/sec ±125.83% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 140 ops/sec ±1.73% (83 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 320,001 ops/sec ±2.76% (87 runs sampled)
tangerine.reverse GET without caching x 124 ops/sec ±0.58% (84 runs sampled)
resolver.reverse with caching x 7,914,721 ops/sec ±1.56% (87 runs sampled)
resolver.reverse without caching x 151 ops/sec ±0.99% (80 runs sampled)
dns.promises.reverse with caching x 8,024,016 ops/sec ±1.10% (88 runs sampled)
dns.promises.reverse without caching x 148 ops/sec ±1.41% (78 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v24.18.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 316,077 ops/sec ±1.95% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 222 ops/sec ±1.97% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 303,774 ops/sec ±0.92% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 205 ops/sec ±1.70% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,089,057 ops/sec ±1.49% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,313 ops/sec ±0.61% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,037,527 ops/sec ±5.38% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 247 ops/sec ±1.54% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,032,955 ops/sec ±0.29% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 228 ops/sec ±1.83% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,054,602 ops/sec ±0.75% (89 runs sampled)
tangerine.resolve POST without caching using Google x 184 ops/sec ±14.66% (68 runs sampled)
tangerine.resolve GET with caching using Google x 1,067,335 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve GET without caching using Google x 176 ops/sec ±9.01% (71 runs sampled)
resolver.resolve with caching using Cloudflare x 8,442,813 ops/sec ±0.90% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 3.23 ops/sec ±132.75% (67 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 313,561 ops/sec ±7.36% (90 runs sampled)
tangerine.reverse GET without caching x 244 ops/sec ±2.05% (82 runs sampled)
resolver.reverse with caching x 8,874,093 ops/sec ±0.96% (84 runs sampled)
resolver.reverse without caching x 14.31 ops/sec ±211.20% (13 runs sampled)
dns.promises.reverse with caching x 8,843,073 ops/sec ±0.84% (85 runs sampled)
dns.promises.reverse without caching x 2.91 ops/sec ±132.62% (66 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.19.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 316,529 ops/sec ±5.40% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 190 ops/sec ±1.76% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 311,677 ops/sec ±1.73% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 212 ops/sec ±1.36% (83 runs sampled)
dns.promises.lookup with caching using Cloudflare x 809 ops/sec ±195.98% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,403 ops/sec ±0.43% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,115,500 ops/sec ±1.73% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 221 ops/sec ±1.38% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,094,346 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 222 ops/sec ±2.37% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,103,365 ops/sec ±0.37% (90 runs sampled)
tangerine.resolve POST without caching using Google x 179 ops/sec ±0.61% (82 runs sampled)
tangerine.resolve GET with caching using Google x 1,093,816 ops/sec ±0.90% (91 runs sampled)
tangerine.resolve GET without caching using Google x 190 ops/sec ±0.50% (82 runs sampled)
resolver.resolve with caching using Cloudflare x 8,012,603 ops/sec ±0.58% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 90.05 ops/sec ±145.29% (79 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare, tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 319,597 ops/sec ±7.83% (89 runs sampled)
tangerine.reverse GET without caching x 221 ops/sec ±1.80% (81 runs sampled)
resolver.reverse with caching x 8,674,502 ops/sec ±1.05% (80 runs sampled)
resolver.reverse without caching x 9.38 ops/sec ±203.44% (21 runs sampled)
dns.promises.reverse with caching x 8,845,685 ops/sec ±0.85% (86 runs sampled)
dns.promises.reverse without caching x 0.17 ops/sec ±95.65% (30 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.20.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 313,443 ops/sec ±7.89% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 284 ops/sec ±1.61% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 307,637 ops/sec ±0.27% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 277 ops/sec ±1.42% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,115,105 ops/sec ±1.43% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,312 ops/sec ±0.47% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,080,202 ops/sec ±0.47% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 306 ops/sec ±1.91% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,077,165 ops/sec ±0.36% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 272 ops/sec ±1.07% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,084,317 ops/sec ±0.27% (89 runs sampled)
tangerine.resolve POST without caching using Google x 237 ops/sec ±0.70% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,072,708 ops/sec ±0.29% (91 runs sampled)
tangerine.resolve GET without caching using Google x 234 ops/sec ±1.01% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 8,502,448 ops/sec ±1.68% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 4.08 ops/sec ±207.66% (19 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v24.21.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,514 ops/sec ±195.07% (85 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 129 ops/sec ±1.41% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 315,170 ops/sec ±0.53% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 126 ops/sec ±1.31% (85 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,325 ops/sec ±195.97% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,397 ops/sec ±0.45% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,082,921 ops/sec ±4.75% (86 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 120 ops/sec ±1.01% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,086,819 ops/sec ±0.75% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 139 ops/sec ±0.82% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,096,386 ops/sec ±0.76% (86 runs sampled)
tangerine.resolve POST without caching using Google x 127 ops/sec ±5.16% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,104,065 ops/sec ±0.33% (90 runs sampled)
tangerine.resolve GET without caching using Google x 123 ops/sec ±0.45% (82 runs sampled)
resolver.resolve with caching using Cloudflare x 3.32 ops/sec ±116.30% (83 runs sampled)
resolver.resolve without caching using Cloudflare x 4.89 ops/sec ±107.94% (78 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 323,553 ops/sec ±7.82% (90 runs sampled)
tangerine.reverse GET without caching x 131 ops/sec ±0.87% (87 runs sampled)
resolver.reverse with caching x 8,942,905 ops/sec ±0.71% (87 runs sampled)
resolver.reverse without caching x 154 ops/sec ±2.38% (81 runs sampled)
dns.promises.reverse with caching x 8,806,067 ops/sec ±1.01% (84 runs sampled)
dns.promises.reverse without caching x 16.72 ops/sec ±175.30% (79 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v24.22.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 585,975 ops/sec ±7.21% (93 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 102 ops/sec ±1.97% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 583,824 ops/sec ±0.19% (92 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 101 ops/sec ±3.21% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 18,841,515 ops/sec ±0.64% (91 runs sampled)
dns.promises.lookup without caching using Cloudflare x 5,498 ops/sec ±0.64% (88 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 2,078,939 ops/sec ±0.63% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 126 ops/sec ±3.15% (79 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,951,291 ops/sec ±0.23% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 117 ops/sec ±1.45% (81 runs sampled)
tangerine.resolve POST with caching using Google x 2,078,017 ops/sec ±0.23% (91 runs sampled)
tangerine.resolve POST without caching using Google x 76.04 ops/sec ±2.90% (91 runs sampled)
tangerine.resolve GET with caching using Google x 2,058,727 ops/sec ±0.23% (92 runs sampled)
tangerine.resolve GET without caching using Google x 74.53 ops/sec ±7.71% (76 runs sampled)
resolver.resolve with caching using Cloudflare x 16,093,947 ops/sec ±1.98% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 98.44 ops/sec ±2.86% (70 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 622,170 ops/sec ±0.31% (92 runs sampled)
tangerine.reverse GET without caching x 121 ops/sec ±0.98% (84 runs sampled)
resolver.reverse with caching x 17,062,402 ops/sec ±0.55% (88 runs sampled)
resolver.reverse without caching x 98.18 ops/sec ±4.20% (70 runs sampled)
dns.promises.reverse with caching x 17,055,437 ops/sec ±0.68% (86 runs sampled)
dns.promises.reverse without caching x 97.86 ops/sec ±2.87% (61 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.22.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,689 ops/sec ±194.95% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 128 ops/sec ±1.07% (85 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 302,812 ops/sec ±0.33% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 136 ops/sec ±0.84% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,062 ops/sec ±195.98% (78 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,386 ops/sec ±0.77% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,785 ops/sec ±195.68% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 142 ops/sec ±0.87% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,055,578 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 135 ops/sec ±1.14% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,081,328 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve POST without caching using Google x 130 ops/sec ±0.36% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,078,907 ops/sec ±0.60% (90 runs sampled)
tangerine.resolve GET without caching using Google x 127 ops/sec ±0.24% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 7,914,959 ops/sec ±8.37% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 45.24 ops/sec ±135.73% (77 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,696 ops/sec ±194.96% (90 runs sampled)
tangerine.reverse GET without caching x 141 ops/sec ±0.90% (83 runs sampled)
resolver.reverse with caching x 8,781,116 ops/sec ±0.74% (87 runs sampled)
resolver.reverse without caching x 155 ops/sec ±0.62% (81 runs sampled)
dns.promises.reverse with caching x 8,689,713 ops/sec ±0.86% (86 runs sampled)
dns.promises.reverse without caching x 10.57 ops/sec ±182.57% (77 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v24.22.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,787 ops/sec ±194.86% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 217 ops/sec ±1.43% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 309,104 ops/sec ±0.29% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 271 ops/sec ±1.37% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,071,378 ops/sec ±1.21% (83 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,265 ops/sec ±0.53% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,051,579 ops/sec ±5.37% (84 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 226 ops/sec ±2.19% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,083,981 ops/sec ±0.32% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 239 ops/sec ±2.61% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,073,066 ops/sec ±0.57% (90 runs sampled)
tangerine.resolve POST without caching using Google x 241 ops/sec ±0.59% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,080,799 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Google x 261 ops/sec ±0.34% (87 runs sampled)
resolver.resolve with caching using Cloudflare x 0.11 ops/sec ±30.83% (5 runs sampled)
resolver.resolve without caching using Cloudflare x 0.12 ops/sec ±42.47% (5 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v24.22.3

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 308,177 ops/sec ±7.99% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 217 ops/sec ±2.67% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 309,213 ops/sec ±1.68% (83 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 281 ops/sec ±2.05% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,492 ops/sec ±195.97% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,251 ops/sec ±0.88% (81 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,066,685 ops/sec ±1.37% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 283 ops/sec ±1.87% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,059,529 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 245 ops/sec ±2.01% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,056,658 ops/sec ±0.32% (86 runs sampled)
tangerine.resolve POST without caching using Google x 451 ops/sec ±3.70% (77 runs sampled)
tangerine.resolve GET with caching using Google x 1,060,411 ops/sec ±0.51% (90 runs sampled)
tangerine.resolve GET without caching using Google x 490 ops/sec ±2.17% (80 runs sampled)
resolver.resolve with caching using Cloudflare x 4.20 ops/sec ±137.76% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 0.25 ops/sec ±107.09% (5 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 315,109 ops/sec ±5.60% (89 runs sampled)
tangerine.reverse GET without caching x 279 ops/sec ±1.78% (80 runs sampled)
resolver.reverse with caching x 5.66 ops/sec ±145.39% (85 runs sampled)
resolver.reverse without caching x 0.11 ops/sec ±30.83% (5 runs sampled)
dns.promises.reverse with caching x 8,486,248 ops/sec ±0.87% (84 runs sampled)
dns.promises.reverse without caching x 0.06 ops/sec ±140.11% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.23.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,408 ops/sec ±195.55% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 68.17 ops/sec ±7.69% (70 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 577,957 ops/sec ±1.67% (86 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 66.32 ops/sec ±7.86% (70 runs sampled)
dns.promises.lookup with caching using Cloudflare x 18,279,911 ops/sec ±1.14% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 4,815 ops/sec ±2.04% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,475 ops/sec ±195.88% (87 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 83.21 ops/sec ±3.84% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 2,258,239 ops/sec ±0.38% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 74.11 ops/sec ±4.36% (74 runs sampled)
tangerine.resolve POST with caching using Google x 2,166,515 ops/sec ±0.48% (88 runs sampled)
tangerine.resolve POST without caching using Google x 206 ops/sec ±0.60% (89 runs sampled)
tangerine.resolve GET with caching using Google x 2,180,358 ops/sec ±1.66% (91 runs sampled)
tangerine.resolve GET without caching using Google x 163 ops/sec ±9.01% (73 runs sampled)
resolver.resolve with caching using Cloudflare x 16,020,845 ops/sec ±0.70% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 68.30 ops/sec ±3.05% (58 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,668 ops/sec ±195.49% (91 runs sampled)
tangerine.reverse GET without caching x 76.35 ops/sec ±9.78% (78 runs sampled)
resolver.reverse with caching x 16,165,828 ops/sec ±1.19% (87 runs sampled)
resolver.reverse without caching x 61.92 ops/sec ±11.72% (60 runs sampled)
dns.promises.reverse with caching x 15,986,882 ops/sec ±1.73% (85 runs sampled)
dns.promises.reverse without caching x 63.87 ops/sec ±4.65% (64 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v24.24.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 616,397 ops/sec ±4.26% (92 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 140 ops/sec ±2.27% (85 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 598,458 ops/sec ±0.20% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 119 ops/sec ±0.88% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 13,690,826 ops/sec ±1.36% (78 runs sampled)
dns.promises.lookup without caching using Cloudflare x 6,412 ops/sec ±0.92% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 2,143,274 ops/sec ±0.89% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 132 ops/sec ±0.92% (89 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 2,174,150 ops/sec ±0.26% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 130 ops/sec ±1.56% (81 runs sampled)
tangerine.resolve POST with caching using Google x 2,173,954 ops/sec ±0.56% (91 runs sampled)
tangerine.resolve POST without caching using Google x 110 ops/sec ±17.05% (70 runs sampled)
tangerine.resolve GET with caching using Google x 2,182,295 ops/sec ±0.35% (89 runs sampled)
tangerine.resolve GET without caching using Google x 91.93 ops/sec ±9.33% (74 runs sampled)
resolver.resolve with caching using Cloudflare x 13,447,178 ops/sec ±3.00% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 115 ops/sec ±40.28% (70 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare, tangerine.resolve GET without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 603,858 ops/sec ±0.35% (92 runs sampled)
tangerine.reverse GET without caching x 138 ops/sec ±0.60% (82 runs sampled)
resolver.reverse with caching x 14,138,269 ops/sec ±0.50% (91 runs sampled)
resolver.reverse without caching x 151 ops/sec ±0.74% (89 runs sampled)
dns.promises.reverse with caching x 14,049,462 ops/sec ±0.63% (88 runs sampled)
dns.promises.reverse without caching x 149 ops/sec ±0.80% (88 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v25.2.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,504 ops/sec ±195.19% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 118 ops/sec ±2.46% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 341,247 ops/sec ±0.36% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 119 ops/sec ±6.76% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,273,047 ops/sec ±1.94% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,255 ops/sec ±1.11% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,200,168 ops/sec ±1.70% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 132 ops/sec ±0.46% (88 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,179,037 ops/sec ±0.31% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 120 ops/sec ±0.89% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,159,414 ops/sec ±2.50% (89 runs sampled)
tangerine.resolve POST without caching using Google x 122 ops/sec ±3.58% (83 runs sampled)
tangerine.resolve GET with caching using Google x 1,166,324 ops/sec ±3.01% (88 runs sampled)
tangerine.resolve GET without caching using Google x 120 ops/sec ±0.48% (81 runs sampled)
resolver.resolve with caching using Cloudflare x 8,890,562 ops/sec ±2.49% (82 runs sampled)
resolver.resolve without caching using Cloudflare x 147 ops/sec ±1.08% (86 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 342,190 ops/sec ±8.40% (90 runs sampled)
tangerine.reverse GET without caching x 128 ops/sec ±0.83% (86 runs sampled)
resolver.reverse with caching x 9,145,218 ops/sec ±0.55% (85 runs sampled)
resolver.reverse without caching x 155 ops/sec ±0.63% (82 runs sampled)
dns.promises.reverse with caching x 9,157,969 ops/sec ±0.45% (89 runs sampled)
dns.promises.reverse without caching x 5.11 ops/sec ±189.52% (76 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v25.3.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,178 ops/sec ±195.33% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 86.96 ops/sec ±1.37% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 340,510 ops/sec ±0.25% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 89.52 ops/sec ±1.42% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,352 ops/sec ±195.97% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,261 ops/sec ±0.86% (83 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,099 ops/sec ±195.82% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 88.57 ops/sec ±0.78% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,182,619 ops/sec ±0.51% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 89.35 ops/sec ±9.03% (88 runs sampled)
tangerine.resolve POST with caching using Google x 1,174,915 ops/sec ±2.35% (89 runs sampled)
tangerine.resolve POST without caching using Google x 129 ops/sec ±9.63% (75 runs sampled)
tangerine.resolve GET with caching using Google x 1,187,141 ops/sec ±0.30% (89 runs sampled)
tangerine.resolve GET without caching using Google x 195 ops/sec ±0.85% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 8,288,775 ops/sec ±10.11% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 105 ops/sec ±0.63% (82 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,146 ops/sec ±195.30% (90 runs sampled)
tangerine.reverse GET without caching x 88.05 ops/sec ±0.92% (83 runs sampled)
resolver.reverse with caching x 8,812,418 ops/sec ±0.46% (85 runs sampled)
resolver.reverse without caching x 3.08 ops/sec ±203.97% (19 runs sampled)
dns.promises.reverse with caching x 8,647,756 ops/sec ±2.62% (87 runs sampled)
dns.promises.reverse without caching x 0.09 ops/sec ±139.17% (6 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.4.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 338,506 ops/sec ±2.96% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 252 ops/sec ±1.53% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 328,384 ops/sec ±0.24% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 256 ops/sec ±2.15% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,091,995 ops/sec ±0.78% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,114 ops/sec ±0.68% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,178,120 ops/sec ±0.63% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 268 ops/sec ±1.42% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,158,024 ops/sec ±0.37% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 263 ops/sec ±1.56% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,126,115 ops/sec ±2.39% (89 runs sampled)
tangerine.resolve POST without caching using Google x 203 ops/sec ±1.10% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,124,263 ops/sec ±3.04% (88 runs sampled)
tangerine.resolve GET without caching using Google x 231 ops/sec ±0.71% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 8,795,845 ops/sec ±0.45% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 299 ops/sec ±1.31% (69 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 346,432 ops/sec ±0.67% (87 runs sampled)
tangerine.reverse GET without caching x 257 ops/sec ±1.24% (83 runs sampled)
resolver.reverse with caching x 8,836,675 ops/sec ±0.85% (83 runs sampled)
resolver.reverse without caching x 11.00 ops/sec ±189.21% (38 runs sampled)
dns.promises.reverse with caching x 8,483,041 ops/sec ±1.55% (84 runs sampled)
dns.promises.reverse without caching x 1.79 ops/sec ±162.11% (82 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.5.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 336,308 ops/sec ±3.97% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 142 ops/sec ±24.14% (42 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 331,518 ops/sec ±0.25% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 317 ops/sec ±5.55% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,144,557 ops/sec ±0.80% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,269 ops/sec ±0.69% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,173,581 ops/sec ±0.26% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 336 ops/sec ±1.29% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,154,032 ops/sec ±0.25% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 211 ops/sec ±21.96% (60 runs sampled)
tangerine.resolve POST with caching using Google x 1,143,112 ops/sec ±2.40% (87 runs sampled)
tangerine.resolve POST without caching using Google x 247 ops/sec ±18.82% (74 runs sampled)
tangerine.resolve GET with caching using Google x 1,169,919 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Google x 312 ops/sec ±9.26% (78 runs sampled)
resolver.resolve with caching using Cloudflare x 8,264,910 ops/sec ±3.31% (82 runs sampled)
resolver.resolve without caching using Cloudflare x 322 ops/sec ±40.27% (68 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare, tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 337,763 ops/sec ±4.41% (90 runs sampled)
tangerine.reverse GET without caching x 334 ops/sec ±1.57% (82 runs sampled)
resolver.reverse with caching x 8,764,547 ops/sec ±1.05% (84 runs sampled)
resolver.reverse without caching x 20.89 ops/sec ±188.69% (22 runs sampled)
dns.promises.reverse with caching x 8,832,576 ops/sec ±0.52% (87 runs sampled)
dns.promises.reverse without caching x 6.82 ops/sec ±176.67% (70 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.6.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,022 ops/sec ±195.41% (85 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 46.93 ops/sec ±6.02% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 329,068 ops/sec ±1.17% (87 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 47.00 ops/sec ±5.36% (77 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,120,744 ops/sec ±2.31% (81 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,219 ops/sec ±0.75% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,127 ops/sec ±195.81% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 47.64 ops/sec ±5.35% (78 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,183,153 ops/sec ±0.42% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 47.85 ops/sec ±5.73% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,167 ops/sec ±195.80% (90 runs sampled)
tangerine.resolve POST without caching using Google x 52.32 ops/sec ±14.47% (67 runs sampled)
tangerine.resolve GET with caching using Google x 1,168,373 ops/sec ±2.94% (89 runs sampled)
tangerine.resolve GET without caching using Google x 61.96 ops/sec ±11.75% (66 runs sampled)
resolver.resolve with caching using Cloudflare x 8,658,908 ops/sec ±0.86% (83 runs sampled)
resolver.resolve without caching using Cloudflare x 53.79 ops/sec ±0.56% (84 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,107 ops/sec ±195.37% (90 runs sampled)
tangerine.reverse GET without caching x 47.62 ops/sec ±5.44% (78 runs sampled)
resolver.reverse with caching x 8,843,572 ops/sec ±1.73% (86 runs sampled)
resolver.reverse without caching x 53.71 ops/sec ±0.41% (84 runs sampled)
dns.promises.reverse with caching x 8,869,703 ops/sec ±2.34% (85 runs sampled)
dns.promises.reverse without caching x 54.03 ops/sec ±0.34% (85 runs sampled)
Fastest without caching is: dns.promises.reverse without caching
```

##### Node.js v25.6.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,041 ops/sec ±195.41% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 46.90 ops/sec ±7.12% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 329,597 ops/sec ±1.03% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 47.84 ops/sec ±5.63% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,033,729 ops/sec ±1.66% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,175 ops/sec ±0.61% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,066 ops/sec ±195.81% (86 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 48.96 ops/sec ±6.55% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,133,219 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 47.66 ops/sec ±5.34% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,132 ops/sec ±195.81% (89 runs sampled)
tangerine.resolve POST without caching using Google x 48.55 ops/sec ±13.69% (66 runs sampled)
tangerine.resolve GET with caching using Google x 1,130,722 ops/sec ±2.88% (89 runs sampled)
tangerine.resolve GET without caching using Google x 53.90 ops/sec ±10.91% (67 runs sampled)
resolver.resolve with caching using Cloudflare x 8,443,169 ops/sec ±2.56% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 53.86 ops/sec ±0.65% (84 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,105 ops/sec ±195.39% (89 runs sampled)
tangerine.reverse GET without caching x 48.86 ops/sec ±6.37% (80 runs sampled)
resolver.reverse with caching x 8,883,018 ops/sec ±0.41% (86 runs sampled)
resolver.reverse without caching x 54.19 ops/sec ±0.53% (85 runs sampled)
dns.promises.reverse with caching x 8,752,480 ops/sec ±2.56% (86 runs sampled)
dns.promises.reverse without caching x 54.28 ops/sec ±0.35% (85 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v25.7.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 873 ops/sec ±195.51% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 58.82 ops/sec ±7.44% (74 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 333,990 ops/sec ±1.19% (86 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 53.11 ops/sec ±10.66% (70 runs sampled)
dns.promises.lookup with caching using Cloudflare x 626 ops/sec ±195.99% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,470 ops/sec ±0.50% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,243 ops/sec ±195.79% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 57.08 ops/sec ±11.16% (74 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,132,703 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 56.05 ops/sec ±5.64% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,497 ops/sec ±195.73% (88 runs sampled)
tangerine.resolve POST without caching using Google x 60.56 ops/sec ±7.75% (77 runs sampled)
tangerine.resolve GET with caching using Google x 1,096,216 ops/sec ±2.92% (88 runs sampled)
tangerine.resolve GET without caching using Google x 41.16 ops/sec ±24.89% (66 runs sampled)
resolver.resolve with caching using Cloudflare x 8,732,718 ops/sec ±2.67% (86 runs sampled)
resolver.resolve without caching using Cloudflare x 65.84 ops/sec ±1.17% (78 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,193 ops/sec ±195.33% (88 runs sampled)
tangerine.reverse GET without caching x 56.89 ops/sec ±11.00% (73 runs sampled)
resolver.reverse with caching x 8,938,970 ops/sec ±0.65% (88 runs sampled)
resolver.reverse without caching x 66.14 ops/sec ±2.95% (78 runs sampled)
dns.promises.reverse with caching x 8,783,854 ops/sec ±1.77% (87 runs sampled)
dns.promises.reverse without caching x 67.14 ops/sec ±0.80% (79 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v25.8.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 348,234 ops/sec ±1.43% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 245 ops/sec ±1.75% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 340,115 ops/sec ±0.72% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 223 ops/sec ±2.25% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,759 ops/sec ±195.97% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,223 ops/sec ±0.55% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,224,642 ops/sec ±0.58% (87 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 248 ops/sec ±1.54% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,168,649 ops/sec ±0.55% (85 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 264 ops/sec ±1.04% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,411 ops/sec ±195.76% (87 runs sampled)
tangerine.resolve POST without caching using Google x 178 ops/sec ±24.83% (67 runs sampled)
tangerine.resolve GET with caching using Google x 1,188,395 ops/sec ±0.40% (88 runs sampled)
tangerine.resolve GET without caching using Google x 237 ops/sec ±14.93% (74 runs sampled)
resolver.resolve with caching using Cloudflare x 8.39 ops/sec ±196.00% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 109 ops/sec ±113.88% (68 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 346,448 ops/sec ±4.35% (86 runs sampled)
tangerine.reverse GET without caching x 259 ops/sec ±1.42% (83 runs sampled)
resolver.reverse with caching x 9,199,217 ops/sec ±0.52% (88 runs sampled)
resolver.reverse without caching x 13.67 ops/sec ±188.06% (45 runs sampled)
dns.promises.reverse with caching x 9,227,637 ops/sec ±0.33% (89 runs sampled)
dns.promises.reverse without caching x 0.07 ops/sec ±133.35% (5 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.8.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,355 ops/sec ±195.19% (83 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 269 ops/sec ±2.80% (84 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 334,496 ops/sec ±0.27% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 244 ops/sec ±1.43% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,517 ops/sec ±195.97% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,220 ops/sec ±0.38% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,139,287 ops/sec ±4.23% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 236 ops/sec ±26.30% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,125,029 ops/sec ±0.27% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 293 ops/sec ±1.12% (86 runs sampled)
tangerine.resolve POST with caching using Google x 1,128,117 ops/sec ±0.92% (90 runs sampled)
tangerine.resolve POST without caching using Google x 260 ops/sec ±25.39% (73 runs sampled)
tangerine.resolve GET with caching using Google x 1,135,671 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Google x 241 ops/sec ±10.99% (69 runs sampled)
resolver.resolve with caching using Cloudflare x 8,773,118 ops/sec ±0.48% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 349 ops/sec ±1.03% (83 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 354,580 ops/sec ±0.62% (90 runs sampled)
tangerine.reverse GET without caching x 267 ops/sec ±1.28% (84 runs sampled)
resolver.reverse with caching x 9,140,305 ops/sec ±0.46% (88 runs sampled)
resolver.reverse without caching x 6.54 ops/sec ±203.50% (23 runs sampled)
dns.promises.reverse with caching x 8,494,566 ops/sec ±1.80% (73 runs sampled)
dns.promises.reverse without caching x 1.01 ops/sec ±129.09% (82 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.8.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 337,799 ops/sec ±2.22% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 116 ops/sec ±1.46% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 329,609 ops/sec ±0.60% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 111 ops/sec ±4.43% (81 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,196,116 ops/sec ±2.05% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,170 ops/sec ±0.82% (83 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,189,981 ops/sec ±0.55% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 113 ops/sec ±1.51% (78 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,145,065 ops/sec ±0.25% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 121 ops/sec ±1.25% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,146,100 ops/sec ±0.30% (90 runs sampled)
tangerine.resolve POST without caching using Google x 126 ops/sec ±1.23% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,154,646 ops/sec ±0.35% (90 runs sampled)
tangerine.resolve GET without caching using Google x 122 ops/sec ±1.32% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 8,358,853 ops/sec ±3.53% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 6.60 ops/sec ±207.46% (13 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 339,382 ops/sec ±0.75% (89 runs sampled)
tangerine.reverse GET without caching x 118 ops/sec ±1.51% (80 runs sampled)
resolver.reverse with caching x 5.79 ops/sec ±145.38% (87 runs sampled)
resolver.reverse without caching x 2.76 ops/sec ±100.49% (83 runs sampled)
dns.promises.reverse with caching x 8,581,600 ops/sec ±1.37% (84 runs sampled)
dns.promises.reverse without caching x 28.31 ops/sec ±118.49% (84 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v25.9.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,399 ops/sec ±195.19% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 62.59 ops/sec ±7.07% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 332,607 ops/sec ±1.03% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 64.60 ops/sec ±4.10% (68 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,251,975 ops/sec ±0.92% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,376 ops/sec ±0.68% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,498 ops/sec ±195.75% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 75.46 ops/sec ±3.04% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,145,200 ops/sec ±0.31% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 76.67 ops/sec ±3.34% (74 runs sampled)
tangerine.resolve POST with caching using Google x 1,139,536 ops/sec ±2.24% (88 runs sampled)
tangerine.resolve POST without caching using Google x 128 ops/sec ±11.52% (64 runs sampled)
tangerine.resolve GET with caching using Google x 1,144,499 ops/sec ±2.02% (89 runs sampled)
tangerine.resolve GET without caching using Google x 177 ops/sec ±1.99% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 8,396,407 ops/sec ±1.24% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 85.88 ops/sec ±0.88% (81 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,542 ops/sec ±195.12% (89 runs sampled)
tangerine.reverse GET without caching x 66.17 ops/sec ±8.73% (72 runs sampled)
resolver.reverse with caching x 8,897,862 ops/sec ±0.51% (88 runs sampled)
resolver.reverse without caching x 83.52 ops/sec ±1.99% (79 runs sampled)
dns.promises.reverse with caching x 8,876,441 ops/sec ±2.15% (86 runs sampled)
dns.promises.reverse without caching x 4.85 ops/sec ±184.94% (35 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v26.0.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 325,287 ops/sec ±2.09% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 240 ops/sec ±1.79% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 304,349 ops/sec ±0.42% (87 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 253 ops/sec ±0.95% (85 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,351 ops/sec ±195.97% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,754 ops/sec ±0.90% (82 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 995,499 ops/sec ±0.36% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 282 ops/sec ±1.16% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,000,578 ops/sec ±0.28% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 267 ops/sec ±1.23% (85 runs sampled)
tangerine.resolve POST with caching using Google x 1,015,632 ops/sec ±0.61% (86 runs sampled)
tangerine.resolve POST without caching using Google x 229 ops/sec ±19.05% (71 runs sampled)
tangerine.resolve GET with caching using Google x 1,018,338 ops/sec ±0.49% (88 runs sampled)
tangerine.resolve GET without caching using Google x 303 ops/sec ±14.15% (78 runs sampled)
resolver.resolve with caching using Cloudflare x 7,722,100 ops/sec ±0.65% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 272 ops/sec ±2.41% (74 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 318,951 ops/sec ±8.61% (87 runs sampled)
tangerine.reverse GET without caching x 279 ops/sec ±1.26% (82 runs sampled)
resolver.reverse with caching x 8,141,273 ops/sec ±0.62% (86 runs sampled)
resolver.reverse without caching x 61.05 ops/sec ±152.98% (46 runs sampled)
dns.promises.reverse with caching x 8,337,950 ops/sec ±2.28% (82 runs sampled)
dns.promises.reverse without caching x 0.05 ops/sec ±112.41% (6 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching, resolver.reverse without caching
```

##### Node.js v26.1.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,352 ops/sec ±195.20% (80 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 57.71 ops/sec ±5.27% (69 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 317,440 ops/sec ±0.87% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 68.05 ops/sec ±4.60% (68 runs sampled)
dns.promises.lookup with caching using Cloudflare x 753 ops/sec ±195.99% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,394 ops/sec ±0.78% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,522 ops/sec ±195.72% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 76.30 ops/sec ±4.28% (74 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,071,075 ops/sec ±0.28% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 72.65 ops/sec ±3.10% (72 runs sampled)
tangerine.resolve POST with caching using Google x 1,471 ops/sec ±195.73% (87 runs sampled)
tangerine.resolve POST without caching using Google x 154 ops/sec ±9.74% (76 runs sampled)
tangerine.resolve GET with caching using Google x 1,062,252 ops/sec ±1.84% (87 runs sampled)
tangerine.resolve GET without caching using Google x 167 ops/sec ±6.66% (81 runs sampled)
resolver.resolve with caching using Cloudflare x 8,344,718 ops/sec ±2.58% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 88.97 ops/sec ±1.38% (84 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google, tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,448 ops/sec ±195.13% (84 runs sampled)
tangerine.reverse GET without caching x 75.89 ops/sec ±4.35% (74 runs sampled)
resolver.reverse with caching x 9,102,968 ops/sec ±0.40% (85 runs sampled)
resolver.reverse without caching x 14.85 ops/sec ±163.78% (74 runs sampled)
dns.promises.reverse with caching x 9,133,746 ops/sec ±0.42% (89 runs sampled)
dns.promises.reverse without caching x 0.76 ops/sec ±130.61% (58 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.10.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,015 ops/sec ±195.37% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 47.46 ops/sec ±6.09% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 310,774 ops/sec ±0.81% (92 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 47.89 ops/sec ±5.65% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,461 ops/sec ±195.97% (82 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,280 ops/sec ±0.89% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,078 ops/sec ±195.80% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 48.68 ops/sec ±5.28% (80 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,028,400 ops/sec ±2.82% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 48.35 ops/sec ±5.44% (79 runs sampled)
tangerine.resolve POST with caching using Google x 825 ops/sec ±195.84% (89 runs sampled)
tangerine.resolve POST without caching using Google x 48.49 ops/sec ±13.07% (66 runs sampled)
tangerine.resolve GET with caching using Google x 1,029,689 ops/sec ±2.15% (88 runs sampled)
tangerine.resolve GET without caching using Google x 65.92 ops/sec ±7.88% (67 runs sampled)
resolver.resolve with caching using Cloudflare x 8,912,097 ops/sec ±2.55% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 54.14 ops/sec ±0.42% (84 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,066 ops/sec ±195.35% (90 runs sampled)
tangerine.reverse GET without caching x 48.83 ops/sec ±5.25% (80 runs sampled)
resolver.reverse with caching x 8,738,650 ops/sec ±0.41% (87 runs sampled)
resolver.reverse without caching x 54.45 ops/sec ±0.37% (84 runs sampled)
dns.promises.reverse with caching x 8,277,916 ops/sec ±11.12% (89 runs sampled)
dns.promises.reverse without caching x 54.70 ops/sec ±0.30% (86 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v26.11.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,658 ops/sec ±195.23% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 90.33 ops/sec ±1.04% (86 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 403,499 ops/sec ±0.30% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 97.35 ops/sec ±1.25% (78 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,349 ops/sec ±195.98% (90 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,155 ops/sec ±0.93% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,528,559 ops/sec ±0.36% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 96.73 ops/sec ±0.50% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,501,145 ops/sec ±1.12% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 93.28 ops/sec ±0.70% (88 runs sampled)
tangerine.resolve POST with caching using Google x 1,499,367 ops/sec ±2.83% (89 runs sampled)
tangerine.resolve POST without caching using Google x 166 ops/sec ±8.79% (80 runs sampled)
tangerine.resolve GET with caching using Google x 1,501,087 ops/sec ±2.03% (90 runs sampled)
tangerine.resolve GET without caching using Google x 146 ops/sec ±12.58% (79 runs sampled)
resolver.resolve with caching using Cloudflare x 10,082,937 ops/sec ±2.77% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 103 ops/sec ±1.04% (82 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,707 ops/sec ±195.21% (86 runs sampled)
tangerine.reverse GET without caching x 87.82 ops/sec ±0.85% (84 runs sampled)
resolver.reverse with caching x 10,012,679 ops/sec ±1.39% (87 runs sampled)
resolver.reverse without caching x 100 ops/sec ±2.86% (80 runs sampled)
dns.promises.reverse with caching x 9,980,015 ops/sec ±0.96% (91 runs sampled)
dns.promises.reverse without caching x 30.33 ops/sec ±15.06% (30 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v26.12.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,510 ops/sec ±195.14% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 103 ops/sec ±2.52% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 330,285 ops/sec ±0.29% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 108 ops/sec ±1.58% (74 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,770,391 ops/sec ±0.55% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,390 ops/sec ±1.01% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,744 ops/sec ±195.70% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 109 ops/sec ±1.25% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,143,468 ops/sec ±0.32% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 118 ops/sec ±1.35% (80 runs sampled)
tangerine.resolve POST with caching using Google x 1,700 ops/sec ±195.71% (90 runs sampled)
tangerine.resolve POST without caching using Google x 71.20 ops/sec ±6.29% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,153,132 ops/sec ±2.43% (89 runs sampled)
tangerine.resolve GET without caching using Google x 72.80 ops/sec ±6.44% (88 runs sampled)
resolver.resolve with caching using Cloudflare x 8,304,788 ops/sec ±3.59% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 9.52 ops/sec ±193.29% (23 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,673 ops/sec ±195.04% (89 runs sampled)
tangerine.reverse GET without caching x 107 ops/sec ±1.45% (77 runs sampled)
resolver.reverse with caching x 0.10 ops/sec ±0.01% (5 runs sampled)
resolver.reverse without caching x 0.11 ops/sec ±14.43% (5 runs sampled)
dns.promises.reverse with caching x 14.07 ops/sec ±196.00% (76 runs sampled)
dns.promises.reverse without caching x 34.41 ops/sec ±146.75% (75 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.12.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 640,296 ops/sec ±1.54% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 108 ops/sec ±1.82% (75 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 609,466 ops/sec ±1.44% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 104 ops/sec ±1.99% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,733 ops/sec ±195.98% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 4,988 ops/sec ±3.19% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 2,195,207 ops/sec ±0.39% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 117 ops/sec ±2.19% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,991,566 ops/sec ±1.98% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 110 ops/sec ±2.44% (77 runs sampled)
tangerine.resolve POST with caching using Google x 1,613 ops/sec ±195.84% (86 runs sampled)
tangerine.resolve POST without caching using Google x 60.75 ops/sec ±5.82% (76 runs sampled)
tangerine.resolve GET with caching using Google x 2,024,513 ops/sec ±2.94% (89 runs sampled)
tangerine.resolve GET without caching using Google x 59.88 ops/sec ±6.45% (76 runs sampled)
resolver.resolve with caching using Cloudflare x 16,250,925 ops/sec ±3.38% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 101 ops/sec ±2.44% (72 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 652,265 ops/sec ±1.56% (91 runs sampled)
tangerine.reverse GET without caching x 126 ops/sec ±1.06% (86 runs sampled)
resolver.reverse with caching x 15,934,735 ops/sec ±2.58% (87 runs sampled)
resolver.reverse without caching x 97.04 ops/sec ±2.82% (68 runs sampled)
dns.promises.reverse with caching x 16,091,047 ops/sec ±1.90% (85 runs sampled)
dns.promises.reverse without caching x 99.45 ops/sec ±2.47% (62 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.13.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,574 ops/sec ±195.28% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 89.70 ops/sec ±1.50% (86 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 399,925 ops/sec ±0.77% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 93.23 ops/sec ±1.03% (88 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,475 ops/sec ±195.97% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,199 ops/sec ±0.58% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,804 ops/sec ±195.77% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 89.52 ops/sec ±9.53% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,533,934 ops/sec ±0.24% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 92.60 ops/sec ±1.57% (88 runs sampled)
tangerine.resolve POST with caching using Google x 1,497,172 ops/sec ±2.85% (89 runs sampled)
tangerine.resolve POST without caching using Google x 235 ops/sec ±0.52% (86 runs sampled)
tangerine.resolve GET with caching using Google x 1,518,026 ops/sec ±0.32% (90 runs sampled)
tangerine.resolve GET without caching using Google x 203 ops/sec ±0.82% (88 runs sampled)
resolver.resolve with caching using Cloudflare x 10,229,281 ops/sec ±0.40% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 89.93 ops/sec ±3.22% (72 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,670 ops/sec ±195.24% (86 runs sampled)
tangerine.reverse GET without caching x 94.96 ops/sec ±1.46% (79 runs sampled)
resolver.reverse with caching x 10,385,609 ops/sec ±0.36% (90 runs sampled)
resolver.reverse without caching x 92.31 ops/sec ±2.75% (75 runs sampled)
dns.promises.reverse with caching x 10,392,334 ops/sec ±0.38% (86 runs sampled)
dns.promises.reverse without caching x 93.99 ops/sec ±2.77% (76 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching, dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v26.2.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 321,673 ops/sec ±1.58% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 329 ops/sec ±1.61% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 311,040 ops/sec ±0.16% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 282 ops/sec ±2.02% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,044,036 ops/sec ±0.41% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,322 ops/sec ±0.43% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,058,588 ops/sec ±1.49% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 280 ops/sec ±1.60% (79 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,019,875 ops/sec ±0.48% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 415 ops/sec ±1.62% (85 runs sampled)
tangerine.resolve POST with caching using Google x 1,412 ops/sec ±195.73% (89 runs sampled)
tangerine.resolve POST without caching using Google x 249 ops/sec ±31.58% (69 runs sampled)
tangerine.resolve GET with caching using Google x 1,030,014 ops/sec ±2.11% (90 runs sampled)
tangerine.resolve GET without caching using Google x 386 ops/sec ±12.37% (69 runs sampled)
resolver.resolve with caching using Cloudflare x 8,767,561 ops/sec ±2.54% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 14.26 ops/sec ±190.17% (77 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v26.3.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,583 ops/sec ±194.99% (85 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 133 ops/sec ±0.90% (87 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 308,031 ops/sec ±0.39% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 139 ops/sec ±0.96% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,230 ops/sec ±195.97% (89 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,494 ops/sec ±1.25% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,090,680 ops/sec ±0.28% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 135 ops/sec ±1.38% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,059,772 ops/sec ±0.23% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 138 ops/sec ±0.74% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,040,894 ops/sec ±0.24% (90 runs sampled)
tangerine.resolve POST without caching using Google x 117 ops/sec ±1.24% (80 runs sampled)
tangerine.resolve GET with caching using Google x 1,036,266 ops/sec ±3.54% (90 runs sampled)
tangerine.resolve GET without caching using Google x 127 ops/sec ±0.77% (86 runs sampled)
resolver.resolve with caching using Cloudflare x 4.24 ops/sec ±134.31% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 72.52 ops/sec ±101.93% (80 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare, tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 331,535 ops/sec ±0.17% (91 runs sampled)
tangerine.reverse GET without caching x 135 ops/sec ±1.13% (84 runs sampled)
resolver.reverse with caching x 7,989,906 ops/sec ±0.38% (90 runs sampled)
resolver.reverse without caching x 156 ops/sec ±1.11% (82 runs sampled)
dns.promises.reverse with caching x 7,608,237 ops/sec ±10.57% (89 runs sampled)
dns.promises.reverse without caching x 4.07 ops/sec ±190.87% (73 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v26.3.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,025 ops/sec ±195.37% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 43.21 ops/sec ±5.77% (72 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 313,134 ops/sec ±1.23% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 43.40 ops/sec ±5.73% (73 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,160,490 ops/sec ±0.88% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,317 ops/sec ±0.46% (83 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,041 ops/sec ±195.81% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 46.08 ops/sec ±5.15% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,027,214 ops/sec ±0.47% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 45.14 ops/sec ±5.33% (75 runs sampled)
tangerine.resolve POST with caching using Google x 1,101 ops/sec ±195.79% (89 runs sampled)
tangerine.resolve POST without caching using Google x 39.56 ops/sec ±10.86% (71 runs sampled)
tangerine.resolve GET with caching using Google x 1,022,795 ops/sec ±2.37% (90 runs sampled)
tangerine.resolve GET without caching using Google x 64.47 ops/sec ±6.24% (79 runs sampled)
resolver.resolve with caching using Cloudflare x 8,926,746 ops/sec ±0.47% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 53.48 ops/sec ±0.56% (83 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,062 ops/sec ±195.37% (89 runs sampled)
tangerine.reverse GET without caching x 45.45 ops/sec ±5.65% (75 runs sampled)
resolver.reverse with caching x 8,717,281 ops/sec ±2.20% (87 runs sampled)
resolver.reverse without caching x 54.00 ops/sec ±0.42% (84 runs sampled)
dns.promises.reverse with caching x 8,943,823 ops/sec ±0.36% (89 runs sampled)
dns.promises.reverse without caching x 53.85 ops/sec ±0.49% (84 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v26.4.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 317,716 ops/sec ±2.22% (86 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 202 ops/sec ±1.65% (79 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 311,945 ops/sec ±0.61% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 235 ops/sec ±1.40% (85 runs sampled)
dns.promises.lookup with caching using Cloudflare x 10,047,391 ops/sec ±0.62% (89 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,342 ops/sec ±0.51% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,078,821 ops/sec ±0.30% (91 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 216 ops/sec ±1.23% (85 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,056,592 ops/sec ±0.37% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 251 ops/sec ±1.48% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,066,944 ops/sec ±2.83% (90 runs sampled)
tangerine.resolve POST without caching using Google x 164 ops/sec ±15.19% (75 runs sampled)
tangerine.resolve GET with caching using Google x 1,082,387 ops/sec ±0.34% (91 runs sampled)
tangerine.resolve GET without caching using Google x 217 ops/sec ±7.64% (79 runs sampled)
resolver.resolve with caching using Cloudflare x 8,408,469 ops/sec ±0.46% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 388 ops/sec ±2.00% (80 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 330,759 ops/sec ±0.96% (90 runs sampled)
tangerine.reverse GET without caching x 224 ops/sec ±0.94% (82 runs sampled)
resolver.reverse with caching x 8,452,697 ops/sec ±0.70% (86 runs sampled)
resolver.reverse without caching x 4.55 ops/sec ±228.02% (9 runs sampled)
dns.promises.reverse with caching x 8,408,583 ops/sec ±0.49% (86 runs sampled)
dns.promises.reverse without caching x 0.06 ops/sec ±96.53% (6 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.5.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,281 ops/sec ±195.20% (81 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 60.80 ops/sec ±13.10% (73 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 312,887 ops/sec ±0.23% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 69.98 ops/sec ±2.52% (68 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,917,128 ops/sec ±1.09% (83 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,242 ops/sec ±0.72% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,578 ops/sec ±195.71% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 74.01 ops/sec ±1.51% (71 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,045,885 ops/sec ±0.41% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 78.00 ops/sec ±1.97% (75 runs sampled)
tangerine.resolve POST with caching using Google x 1,048,898 ops/sec ±0.80% (89 runs sampled)
tangerine.resolve POST without caching using Google x 122 ops/sec ±8.59% (74 runs sampled)
tangerine.resolve GET with caching using Google x 1,060,245 ops/sec ±0.33% (90 runs sampled)
tangerine.resolve GET without caching using Google x 157 ops/sec ±1.71% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 8,594,571 ops/sec ±0.46% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 97.40 ops/sec ±2.36% (77 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,510 ops/sec ±195.10% (91 runs sampled)
tangerine.reverse GET without caching x 68.17 ops/sec ±3.79% (74 runs sampled)
resolver.reverse with caching x 8,725,904 ops/sec ±0.73% (82 runs sampled)
resolver.reverse without caching x 91.57 ops/sec ±18.25% (73 runs sampled)
dns.promises.reverse with caching x 8,636,475 ops/sec ±2.65% (85 runs sampled)
dns.promises.reverse without caching x 2.96 ops/sec ±186.59% (51 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v26.5.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,727 ops/sec ±194.91% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 203 ops/sec ±1.06% (85 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 301,874 ops/sec ±0.63% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 204 ops/sec ±1.66% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 9,046,163 ops/sec ±0.51% (89 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,417 ops/sec ±1.41% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,450 ops/sec ±195.74% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 206 ops/sec ±1.05% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,033,359 ops/sec ±0.45% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 206 ops/sec ±0.99% (85 runs sampled)
tangerine.resolve POST with caching using Google x 1,000,963 ops/sec ±2.87% (89 runs sampled)
tangerine.resolve POST without caching using Google x 156 ops/sec ±19.33% (74 runs sampled)
tangerine.resolve GET with caching using Google x 1,028,397 ops/sec ±0.34% (91 runs sampled)
tangerine.resolve GET without caching using Google x 218 ops/sec ±9.71% (80 runs sampled)
resolver.resolve with caching using Cloudflare x 7,836,144 ops/sec ±0.50% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 293 ops/sec ±2.50% (77 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 314,716 ops/sec ±6.48% (89 runs sampled)
tangerine.reverse GET without caching x 207 ops/sec ±0.99% (86 runs sampled)
resolver.reverse with caching x 7,747,377 ops/sec ±0.42% (89 runs sampled)
resolver.reverse without caching x 313 ops/sec ±2.11% (79 runs sampled)
dns.promises.reverse with caching x 7,730,883 ops/sec ±0.85% (88 runs sampled)
dns.promises.reverse without caching x 123 ops/sec ±115.40% (33 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v26.6.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,247 ops/sec ±195.23% (91 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 224 ops/sec ±1.11% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 308,812 ops/sec ±0.17% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 177 ops/sec ±1.17% (83 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,164 ops/sec ±195.98% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,381 ops/sec ±0.44% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,059,220 ops/sec ±1.47% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 201 ops/sec ±0.80% (85 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,041,782 ops/sec ±1.38% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 227 ops/sec ±2.12% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,046,476 ops/sec ±0.27% (90 runs sampled)
tangerine.resolve POST without caching using Google x 171 ops/sec ±3.43% (84 runs sampled)
tangerine.resolve GET with caching using Google x 1,051,933 ops/sec ±0.28% (90 runs sampled)
tangerine.resolve GET without caching using Google x 175 ops/sec ±0.86% (83 runs sampled)
resolver.resolve with caching using Cloudflare x 8,898,284 ops/sec ±2.62% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 356 ops/sec ±1.42% (83 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 332,170 ops/sec ±0.32% (90 runs sampled)
tangerine.reverse GET without caching x 199 ops/sec ±1.48% (85 runs sampled)
resolver.reverse with caching x 8,850,065 ops/sec ±0.46% (85 runs sampled)
resolver.reverse without caching x 11.92 ops/sec ±205.49% (17 runs sampled)
dns.promises.reverse with caching x 8,770,057 ops/sec ±0.54% (87 runs sampled)
dns.promises.reverse without caching x 0.05 ops/sec ±123.85% (6 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.7.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,223 ops/sec ±195.22% (84 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 58.37 ops/sec ±6.24% (73 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 303,778 ops/sec ±0.17% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 59.92 ops/sec ±2.59% (73 runs sampled)
dns.promises.lookup with caching using Cloudflare x 8,912,621 ops/sec ±0.74% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,545 ops/sec ±0.82% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,536 ops/sec ±195.73% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 62.28 ops/sec ±2.83% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,090,436 ops/sec ±0.31% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 64.16 ops/sec ±5.80% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,632 ops/sec ±195.69% (88 runs sampled)
tangerine.resolve POST without caching using Google x 58.24 ops/sec ±5.97% (74 runs sampled)
tangerine.resolve GET with caching using Google x 1,042,467 ops/sec ±2.07% (88 runs sampled)
tangerine.resolve GET without caching using Google x 66.51 ops/sec ±3.24% (80 runs sampled)
resolver.resolve with caching using Cloudflare x 7,969,257 ops/sec ±2.73% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 71.38 ops/sec ±1.39% (70 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,331 ops/sec ±195.19% (88 runs sampled)
tangerine.reverse GET without caching x 62.54 ops/sec ±2.63% (76 runs sampled)
resolver.reverse with caching x 8,146,458 ops/sec ±0.66% (88 runs sampled)
resolver.reverse without caching x 71.33 ops/sec ±1.41% (76 runs sampled)
dns.promises.reverse with caching x 7,426,773 ops/sec ±12.33% (86 runs sampled)
dns.promises.reverse without caching x 71.57 ops/sec ±1.48% (73 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v26.8.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 308,967 ops/sec ±1.09% (87 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 172 ops/sec ±2.32% (78 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 298,394 ops/sec ±0.16% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 220 ops/sec ±1.68% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,218 ops/sec ±195.97% (90 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,403 ops/sec ±0.90% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,064,546 ops/sec ±5.23% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 205 ops/sec ±3.46% (75 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,048,961 ops/sec ±0.50% (91 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 185 ops/sec ±2.06% (77 runs sampled)
tangerine.resolve POST with caching using Google x 1,056,150 ops/sec ±1.12% (91 runs sampled)
tangerine.resolve POST without caching using Google x 199 ops/sec ±1.04% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,067,512 ops/sec ±0.28% (91 runs sampled)
tangerine.resolve GET without caching using Google x 194 ops/sec ±1.52% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 7,656,833 ops/sec ±0.35% (91 runs sampled)
resolver.resolve without caching using Cloudflare x 308 ops/sec ±2.10% (80 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 328,506 ops/sec ±0.37% (91 runs sampled)
tangerine.reverse GET without caching x 178 ops/sec ±2.96% (82 runs sampled)
resolver.reverse with caching x 8,058,459 ops/sec ±0.33% (88 runs sampled)
resolver.reverse without caching x 343 ops/sec ±1.95% (82 runs sampled)
dns.promises.reverse with caching x 8,023,036 ops/sec ±0.44% (89 runs sampled)
dns.promises.reverse without caching x 138 ops/sec ±116.41% (35 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v26.8.2

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,519 ops/sec ±195.20% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 79.78 ops/sec ±4.23% (77 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 383,820 ops/sec ±0.39% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 90.77 ops/sec ±4.11% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,119,433 ops/sec ±0.66% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,945 ops/sec ±1.04% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,532 ops/sec ±195.78% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 88.11 ops/sec ±2.37% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,341,002 ops/sec ±0.72% (82 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 91.96 ops/sec ±1.29% (87 runs sampled)
tangerine.resolve POST with caching using Google x 1,145,601 ops/sec ±1.59% (79 runs sampled)
tangerine.resolve POST without caching using Google x 163 ops/sec ±12.55% (79 runs sampled)
tangerine.resolve GET with caching using Google x 1,039,263 ops/sec ±1.91% (88 runs sampled)
tangerine.resolve GET without caching using Google x 170 ops/sec ±4.74% (78 runs sampled)
resolver.resolve with caching using Cloudflare x 10,366,131 ops/sec ±0.68% (84 runs sampled)
resolver.resolve without caching using Cloudflare x 71.51 ops/sec ±2.33% (70 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,451 ops/sec ±195.30% (87 runs sampled)
tangerine.reverse GET without caching x 89.64 ops/sec ±1.24% (85 runs sampled)
resolver.reverse with caching x 10,810,899 ops/sec ±0.63% (86 runs sampled)
resolver.reverse without caching x 72.79 ops/sec ±3.06% (71 runs sampled)
dns.promises.reverse with caching x 10,647,753 ops/sec ±2.74% (84 runs sampled)
dns.promises.reverse without caching x 71.82 ops/sec ±2.83% (69 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v26.9.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,581 ops/sec ±195.05% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 139 ops/sec ±1.18% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 320,006 ops/sec ±0.18% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 142 ops/sec ±1.77% (84 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,354 ops/sec ±195.97% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,293 ops/sec ±0.52% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,069,965 ops/sec ±4.53% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 141 ops/sec ±0.84% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,065,423 ops/sec ±0.30% (89 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 147 ops/sec ±1.59% (86 runs sampled)
tangerine.resolve POST with caching using Google x 1,074,485 ops/sec ±0.79% (89 runs sampled)
tangerine.resolve POST without caching using Google x 127 ops/sec ±0.97% (85 runs sampled)
tangerine.resolve GET with caching using Google x 1,093,204 ops/sec ±0.32% (88 runs sampled)
tangerine.resolve GET without caching using Google x 127 ops/sec ±0.63% (85 runs sampled)
resolver.resolve with caching using Cloudflare x 0.10 ops/sec ±0.01% (5 runs sampled)
resolver.resolve without caching using Cloudflare x 10.33 ops/sec ±152.27% (80 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 325,007 ops/sec ±5.37% (86 runs sampled)
tangerine.reverse GET without caching x 141 ops/sec ±0.89% (83 runs sampled)
resolver.reverse with caching x 8,550,920 ops/sec ±0.42% (89 runs sampled)
resolver.reverse without caching x 162 ops/sec ±0.64% (85 runs sampled)
dns.promises.reverse with caching x 8,366,848 ops/sec ±2.54% (86 runs sampled)
dns.promises.reverse without caching x 5.00 ops/sec ±189.87% (70 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v27.0.0-alpha.0.0.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,529 ops/sec ±195.20% (83 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 118 ops/sec ±5.70% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 358,398 ops/sec ±2.60% (87 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 128 ops/sec ±1.07% (86 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,776,205 ops/sec ±2.42% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,323 ops/sec ±0.71% (85 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,279,657 ops/sec ±1.67% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 125 ops/sec ±7.62% (87 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,253,170 ops/sec ±2.95% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 133 ops/sec ±0.73% (84 runs sampled)
tangerine.resolve POST with caching using Google x 297 ops/sec ±195.95% (90 runs sampled)
tangerine.resolve POST without caching using Google x 66.25 ops/sec ±1.43% (79 runs sampled)
tangerine.resolve GET with caching using Google x 1,281,679 ops/sec ±0.36% (89 runs sampled)
tangerine.resolve GET without caching using Google x 60.34 ops/sec ±6.78% (75 runs sampled)
resolver.resolve with caching using Cloudflare x 10,898,564 ops/sec ±0.54% (90 runs sampled)
resolver.resolve without caching using Cloudflare x 3.58 ops/sec ±217.30% (11 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 381,547 ops/sec ±0.59% (90 runs sampled)
tangerine.reverse GET without caching x 120 ops/sec ±14.10% (87 runs sampled)
resolver.reverse with caching x 4.20 ops/sec ±137.76% (84 runs sampled)
resolver.reverse without caching x 0.10 ops/sec ±0.01% (5 runs sampled)
dns.promises.reverse with caching x 10,267,000 ops/sec ±2.42% (83 runs sampled)
dns.promises.reverse without caching x 2.17 ops/sec ±183.35% (86 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v27.0.0-alpha.0.1.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 374,031 ops/sec ±2.42% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 206 ops/sec ±1.75% (81 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 371,573 ops/sec ±2.30% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 298 ops/sec ±1.65% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,918,305 ops/sec ±2.34% (86 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,238 ops/sec ±0.94% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,329,308 ops/sec ±0.47% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 221 ops/sec ±2.05% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,262,835 ops/sec ±2.80% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 310 ops/sec ±1.46% (82 runs sampled)
tangerine.resolve POST with caching using Google x 1,311,784 ops/sec ±2.04% (89 runs sampled)
tangerine.resolve POST without caching using Google x 263 ops/sec ±0.71% (88 runs sampled)
tangerine.resolve GET with caching using Google x 1,314,875 ops/sec ±2.10% (90 runs sampled)
tangerine.resolve GET without caching using Google x 236 ops/sec ±0.77% (86 runs sampled)
resolver.resolve with caching using Cloudflare x 5.79 ops/sec ±145.39% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 0.37 ops/sec ±96.51% (5 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Cloudflare
```

**reverse:**

```text
spawnSync /bin/sh ETIMEDOUT
```

##### Node.js v27.0.0-alpha.0.1.1

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,468 ops/sec ±195.24% (81 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 122 ops/sec ±1.61% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 379,226 ops/sec ±0.36% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 114 ops/sec ±1.48% (79 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,847,469 ops/sec ±2.28% (85 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,263 ops/sec ±0.94% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,665 ops/sec ±195.76% (90 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 119 ops/sec ±7.31% (81 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,362,957 ops/sec ±2.81% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 131 ops/sec ±0.77% (87 runs sampled)
tangerine.resolve POST with caching using Google x 1,352,184 ops/sec ±2.12% (87 runs sampled)
tangerine.resolve POST without caching using Google x 73.88 ops/sec ±3.02% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,341,600 ops/sec ±2.94% (91 runs sampled)
tangerine.resolve GET without caching using Google x 68.33 ops/sec ±2.78% (82 runs sampled)
resolver.resolve with caching using Cloudflare x 10,688,636 ops/sec ±0.53% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 143 ops/sec ±1.41% (84 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 384,360 ops/sec ±0.69% (86 runs sampled)
tangerine.reverse GET without caching x 134 ops/sec ±1.54% (82 runs sampled)
resolver.reverse with caching x 11,107,796 ops/sec ±2.63% (87 runs sampled)
resolver.reverse without caching x 144 ops/sec ±1.27% (85 runs sampled)
dns.promises.reverse with caching x 11,041,835 ops/sec ±1.29% (83 runs sampled)
dns.promises.reverse without caching x 145 ops/sec ±1.24% (85 runs sampled)
Fastest without caching is: dns.promises.reverse without caching, resolver.reverse without caching
```

##### Node.js v27.0.0-alpha.0.2.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 459,990 ops/sec ±1.64% (88 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 251 ops/sec ±1.79% (82 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 439,471 ops/sec ±0.23% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 277 ops/sec ±2.55% (82 runs sampled)
dns.promises.lookup with caching using Cloudflare x 15,019,398 ops/sec ±0.79% (88 runs sampled)
dns.promises.lookup without caching using Cloudflare x 3,042 ops/sec ±1.32% (86 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,767,434 ops/sec ±0.63% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 288 ops/sec ±1.78% (83 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,688,535 ops/sec ±0.49% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 295 ops/sec ±9.25% (79 runs sampled)
tangerine.resolve POST with caching using Google x 1,729,527 ops/sec ±1.18% (89 runs sampled)
tangerine.resolve POST without caching using Google x 282 ops/sec ±0.64% (88 runs sampled)
tangerine.resolve GET with caching using Google x 1,732,421 ops/sec ±0.26% (91 runs sampled)
tangerine.resolve GET without caching using Google x 266 ops/sec ±1.28% (89 runs sampled)
resolver.resolve with caching using Cloudflare x 12,468,097 ops/sec ±2.62% (90 runs sampled)
resolver.resolve without caching using Cloudflare x 279 ops/sec ±39.61% (66 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 481,380 ops/sec ±0.59% (89 runs sampled)
tangerine.reverse GET without caching x 268 ops/sec ±2.91% (81 runs sampled)
resolver.reverse with caching x 12,459,486 ops/sec ±0.58% (85 runs sampled)
resolver.reverse without caching x 368 ops/sec ±3.11% (80 runs sampled)
dns.promises.reverse with caching x 12,479,924 ops/sec ±1.96% (88 runs sampled)
dns.promises.reverse without caching x 290 ops/sec ±39.40% (63 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v27.0.0-alpha.0.3.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,585 ops/sec ±195.19% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 106 ops/sec ±7.93% (77 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 360,854 ops/sec ±2.76% (87 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 93.35 ops/sec ±6.97% (74 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,737,550 ops/sec ±2.16% (87 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,182 ops/sec ±1.09% (84 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,261,479 ops/sec ±0.49% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 112 ops/sec ±3.35% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,317,184 ops/sec ±2.70% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 116 ops/sec ±7.03% (81 runs sampled)
tangerine.resolve POST with caching using Google x 1,662 ops/sec ±195.76% (89 runs sampled)
tangerine.resolve POST without caching using Google x 58.47 ops/sec ±5.70% (73 runs sampled)
tangerine.resolve GET with caching using Google x 1,327,818 ops/sec ±2.01% (89 runs sampled)
tangerine.resolve GET without caching using Google x 49.96 ops/sec ±7.87% (66 runs sampled)
resolver.resolve with caching using Cloudflare x 10,833,812 ops/sec ±0.65% (85 runs sampled)
resolver.resolve without caching using Cloudflare x 136 ops/sec ±1.52% (80 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,745 ops/sec ±195.11% (89 runs sampled)
tangerine.reverse GET without caching x 115 ops/sec ±2.31% (78 runs sampled)
resolver.reverse with caching x 10,634,101 ops/sec ±0.68% (87 runs sampled)
resolver.reverse without caching x 138 ops/sec ±1.53% (81 runs sampled)
dns.promises.reverse with caching x 10,482,261 ops/sec ±2.37% (88 runs sampled)
dns.promises.reverse without caching x 134 ops/sec ±1.43% (79 runs sampled)
Fastest without caching is: resolver.reverse without caching
```

##### Node.js v27.0.0-alpha.0.4.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 378,287 ops/sec ±1.88% (84 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 131 ops/sec ±6.02% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 371,499 ops/sec ±2.50% (89 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 136 ops/sec ±1.48% (80 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,843,336 ops/sec ±2.67% (84 runs sampled)
dns.promises.lookup without caching using Cloudflare x 1,383 ops/sec ±1.07% (87 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,512 ops/sec ±195.79% (89 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 140 ops/sec ±0.72% (82 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,369,036 ops/sec ±0.89% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 140 ops/sec ±1.89% (83 runs sampled)
tangerine.resolve POST with caching using Google x 1,383,897 ops/sec ±2.95% (89 runs sampled)
tangerine.resolve POST without caching using Google x 151 ops/sec ±2.05% (81 runs sampled)
tangerine.resolve GET with caching using Google x 1,397,270 ops/sec ±2.47% (87 runs sampled)
tangerine.resolve GET without caching using Google x 151 ops/sec ±1.73% (80 runs sampled)
resolver.resolve with caching using Cloudflare x 10,426,409 ops/sec ±2.52% (88 runs sampled)
resolver.resolve without caching using Cloudflare x 165 ops/sec ±0.65% (83 runs sampled)
Fastest without caching is: resolver.resolve without caching using Cloudflare
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 391,754 ops/sec ±0.94% (84 runs sampled)
tangerine.reverse GET without caching x 141 ops/sec ±0.69% (83 runs sampled)
resolver.reverse with caching x 10,789,063 ops/sec ±0.73% (88 runs sampled)
resolver.reverse without caching x 158 ops/sec ±10.65% (82 runs sampled)
dns.promises.reverse with caching x 10,747,512 ops/sec ±2.24% (88 runs sampled)
dns.promises.reverse without caching x 7.29 ops/sec ±187.46% (63 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

##### Node.js v27.0.0-alpha.0.5.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 636,005 ops/sec ±1.44% (90 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 258 ops/sec ±1.94% (83 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 626,784 ops/sec ±0.36% (91 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 261 ops/sec ±2.42% (83 runs sampled)
dns.promises.lookup with caching using Cloudflare x 1,459 ops/sec ±195.99% (89 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,755 ops/sec ±1.04% (88 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 2,226,372 ops/sec ±1.65% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 281 ops/sec ±1.02% (84 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 2,213,236 ops/sec ±0.52% (90 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 283 ops/sec ±0.91% (87 runs sampled)
tangerine.resolve POST with caching using Google x 2,132,229 ops/sec ±1.45% (88 runs sampled)
tangerine.resolve POST without caching using Google x 379 ops/sec ±1.82% (83 runs sampled)
tangerine.resolve GET with caching using Google x 2,140,693 ops/sec ±2.75% (88 runs sampled)
tangerine.resolve GET without caching using Google x 440 ops/sec ±2.14% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 18,086,061 ops/sec ±2.82% (87 runs sampled)
resolver.resolve without caching using Cloudflare x 153 ops/sec ±4.36% (65 runs sampled)
Fastest without caching is: tangerine.resolve GET without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 673,067 ops/sec ±1.43% (87 runs sampled)
tangerine.reverse GET without caching x 282 ops/sec ±1.44% (85 runs sampled)
resolver.reverse with caching x 18,286,231 ops/sec ±0.66% (86 runs sampled)
resolver.reverse without caching x 156 ops/sec ±4.14% (60 runs sampled)
dns.promises.reverse with caching x 18,998,559 ops/sec ±1.80% (87 runs sampled)
dns.promises.reverse without caching x 148 ops/sec ±4.16% (61 runs sampled)
Fastest without caching is: tangerine.reverse GET without caching
```

##### Node.js v27.0.0-alpha.0.6.0

**lookup:**

```text
Started: lookup
tangerine.lookup POST with caching using Cloudflare x 1,641 ops/sec ±195.13% (89 runs sampled)
tangerine.lookup POST without caching using Cloudflare x 89.13 ops/sec ±1.59% (84 runs sampled)
tangerine.lookup GET with caching using Cloudflare x 368,709 ops/sec ±0.40% (90 runs sampled)
tangerine.lookup GET without caching using Cloudflare x 88.25 ops/sec ±9.23% (75 runs sampled)
dns.promises.lookup with caching using Cloudflare x 12,854,071 ops/sec ±2.58% (83 runs sampled)
dns.promises.lookup without caching using Cloudflare x 2,204 ops/sec ±0.98% (88 runs sampled)
Fastest without caching is: dns.promises.lookup without caching using Cloudflare
```

**resolve:**

```text
Started: resolve
tangerine.resolve POST with caching using Cloudflare x 1,659 ops/sec ±195.75% (88 runs sampled)
tangerine.resolve POST without caching using Cloudflare x 91.69 ops/sec ±8.71% (76 runs sampled)
tangerine.resolve GET with caching using Cloudflare x 1,291,201 ops/sec ±2.67% (88 runs sampled)
tangerine.resolve GET without caching using Cloudflare x 92.21 ops/sec ±3.06% (74 runs sampled)
tangerine.resolve POST with caching using Google x 1,291,888 ops/sec ±3.20% (85 runs sampled)
tangerine.resolve POST without caching using Google x 224 ops/sec ±0.80% (87 runs sampled)
tangerine.resolve GET with caching using Google x 1,310,362 ops/sec ±0.57% (90 runs sampled)
tangerine.resolve GET without caching using Google x 208 ops/sec ±0.77% (84 runs sampled)
resolver.resolve with caching using Cloudflare x 10,746,831 ops/sec ±2.49% (89 runs sampled)
resolver.resolve without caching using Cloudflare x 108 ops/sec ±0.97% (84 runs sampled)
Fastest without caching is: tangerine.resolve POST without caching using Google
```

**reverse:**

```text
Started: reverse
tangerine.reverse GET with caching x 1,625 ops/sec ±195.16% (89 runs sampled)
tangerine.reverse GET without caching x 96.13 ops/sec ±0.68% (81 runs sampled)
resolver.reverse with caching x 10,881,887 ops/sec ±0.53% (88 runs sampled)
resolver.reverse without caching x 108 ops/sec ±0.66% (85 runs sampled)
dns.promises.reverse with caching x 10,890,489 ops/sec ±2.25% (85 runs sampled)
dns.promises.reverse without caching x 107 ops/sec ±0.96% (84 runs sampled)
Fastest without caching is: resolver.reverse without caching, dns.promises.reverse without caching
```

</details>

<!-- BENCHMARK_RESULTS_END -->

---

The benchmarks above are automatically updated daily via `.github/workflows/daily-benchmarks.yml`.

You can also [run the benchmarks yourself](#benchmarks).

---

Also see this [write-up](https://samknows.com/blog/dns-over-https-performance) on UDP-based DNS versus DNS over HTTPS ("DoH") benchmarks.

**Speed could be increased** by switching to use [undici streams](https://undici.nodejs.org/#/?id=undicistreamurl-options-factory-promise) and [getStream.buffer](https://github.com/sindresorhus/get-stream) (pull request is welcome).

### HTTP Library Benchmarks

Originally we wrote this library using [got](https://github.com/sindresorhus/got) – however after running benchmarks and learning of [how performant](https://github.com/sindresorhus/got/issues/1419) undici is, we weren't happy – and we rewrote it with [undici](https://github.com/nodejs/undici).  Here are test results from the latest versions of all HTTP libraries against our real-world API (both client and server running locally):

> Node v18.14.2 on MacBook Air M1 16GB (using real-world API server):

```sh
node --version
v18.14.2

> BENCHMARK_HOST="127.0.0.1" BENCHMARK_PORT="4000" BENCHMARK_PATH="/v1/test" node benchmarks/http
http.request POST request x 765 ops/sec ±9.83% (72 runs sampled)
http.request GET request x 1,000 ops/sec ±3.88% (85 runs sampled)
undici GET request x 2,740 ops/sec ±5.92% (78 runs sampled)
undici POST request x 1,247 ops/sec ±0.61% (88 runs sampled)
axios GET request x 792 ops/sec ±7.78% (76 runs sampled)
axios POST request x 717 ops/sec ±13.85% (69 runs sampled)
got GET request x 1,234 ops/sec ±21.10% (67 runs sampled)
got POST request x 113 ops/sec ±168.45% (37 runs sampled)
fetch GET request x 977 ops/sec ±38.12% (51 runs sampled)
fetch POST request x 708 ops/sec ±23.64% (65 runs sampled)
request GET request x 1,152 ops/sec ±40.48% (49 runs sampled)
request POST request x 947 ops/sec ±1.35% (86 runs sampled)
superagent GET request x 148 ops/sec ±139.32% (31 runs sampled)
superagent POST request x 571 ops/sec ±40.14% (54 runs sampled)
phin GET request x 252 ops/sec ±158.51% (50 runs sampled)
phin POST request x 714 ops/sec ±17.39% (62 runs sampled)
Fastest is undici GET request
```


## Contributors

| Name              | Website                    |
| ----------------- | -------------------------- |
| **Forward Email** | <https://forwardemail.net> |


## License

[MIT](LICENSE) © [Forward Email](https://forwardemail.net)


##

<a href="#"><img src="https://raw.githubusercontent.com/forwardemail/nodejs-dns-over-https-tangerine/main/media/footer.png" alt="#" /></a>
