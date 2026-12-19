---
id: 45bffe7c2ffb
candidate: true
title: CVE-2026-115528 - wolfSSL TLS connect without cert
date: 2026-12-19 10:12:56 +0000
categories:
- Daily Signal
tags:
- security-news
- advisory
- watchlist
severity: info
must_know: false
sources:
- name: Recent CVEs (CVEFeed mirror of NVD)
  url: https://cvefeed.io/vuln/detail/CVE-2026-115528
cve: CVE-2026-115528
kev: false
---

CVE ID : CVE-2026-115528 Published : Dec. 19, 2026, 8:08 a.m. | 1 hour, 33 minutes ago Description : With curl built against wolfSSL, curl successfully and without complaints completes a TLS 1.2 handshake with a server that sends no certificate at all (anonymous DH suite), without using `--insecure` or similar.
