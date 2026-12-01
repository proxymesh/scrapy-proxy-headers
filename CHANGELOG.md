# Changelog

## [Unreleased]

## [0.4.0] - 2026-12-01

### Security

- Raise the Scrapy minimum from 2.17.0 to 2.20.0 so installs include the fixes for GHSA-fwm7-29m4-rrj9 (FilesPipeline/ImagesPipeline sending S3 traffic over plaintext HTTP), GHSA-q7wc-mr9r-gcjh (link extractors and SitemapSpider following `file://`, `ftp://`, and `s3://` URLs from crawled pages), and CVE-2017-14158 (unbounded in-memory responses). Scrapy 2.20.0 requires Python 3.11+.


## [0.3.0] - 2026-11-16

### Added

- On Scrapy 2.20.0 and newer, detect native `request.meta["proxy_headers"]` support and let Scrapy send those CONNECT headers. This package does not send them again. It copies the proxy's CONNECT response headers, such as `X-ProxyMesh-IP`, onto the Scrapy response.
- `scrapy_proxy_headers.PROXY_HEADERS_MODE` is `native` when Scrapy provides `get_proxy_headers`, and `legacy` otherwise. It is not a Scrapy setting.
- Cache CONNECT response headers by proxy URL and normalized `proxy_headers`, so a different header set does not reuse another set's `X-ProxyMesh-IP`.
- On Scrapy 2.17 through 2.19, open a separate CONNECT tunnel for each `proxy_headers` set. Those releases otherwise pool tunnels by proxy host, port, and auth only.
- Local tests that run a CONNECT proxy and an HTTPS target. CI checks Scrapy 2.17.0, 2.19.0, the latest PyPI release, and Scrapy master on Python 3.10 and 3.13.

### Changed

- Remove the Scrapy `<2.20` cap added in 0.2.2. Require Scrapy >=2.17.0 with no upper cap.
- Require Python 3.10 or newer, matching Scrapy 2.17.0. Scrapy 2.20.0 and master require Python 3.11+.
- Document `async def start()`. Scrapy 2.16 removed `start_requests()`.
- Document that `X-ProxyMesh-Country` is only honored by some ProxyMesh proxies. See https://docs.proxymesh.com/.

## [0.2.2] - 2026-11-09

### Security

- Reject a CR or LF in a CONNECT `proxy_headers` name or value so it cannot add extra lines to the CONNECT request (#18).
- Parse the CONNECT response from the reassembled buffer and stop at the first header terminator, so a header split across TCP chunks is kept (#18).
- Leave origin headers already on the HTTPS response unchanged when CONNECT headers are merged. New proxy headers such as `X-ProxyMesh-IP` are still copied (#18).
- Raise the Scrapy minimum from 2.14.2 to 2.17.0 so installs include the fix for CVE-2026-84366 / GHSA-76g3-c3x4-crvx (signed `s3://` requests sent over plaintext HTTP) (#17).

### Changed

- Require Scrapy >=2.17.0,<2.20. Scrapy 2.20.0 (2026-11-06) removed `_TunnelingTCP4ClientEndpoint`, which this release still imports. Native `proxy_headers` support is not part of 0.2.2.
- Run `test_header_safety.py` in the proxy integration job (#18).
- Document that CONNECT headers do not overwrite headers the origin already sent.
- Pin GitHub Actions jobs to `ubuntu-24.04` (#15).
- Group Dependabot updates and auto-merge Dependabot version updates, including GitHub Actions bumps (#11, #13, #14).
