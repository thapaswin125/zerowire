---
id: 2257fcefb7bd
candidate: true
title: CVE-2026-111954 - upload reader failed redirect UAF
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
  url: https://cvefeed.io/vuln/detail/CVE-2026-111954
cve: CVE-2026-111954
kev: false
---

CVE ID : CVE-2026-111954 Published : Dec. 19, 2026, 8:07 a.m. | 1 hour, 33 minutes ago Description : When resetting the request state between two requests, the function does not properly clear the pending rewind flag, which leaves an outdated client reader stack attached to the session handle.
