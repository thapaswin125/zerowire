---
id: 1d4af1a9cabc
candidate: true
title: CVE-2026-111878 - OpenSSL provider UAF on TLS shutdown
date: 2026-12-19 10:12:56 +0000
categories:
- Daily Signal
tags:
- memory-corruption
- security-news
- advisory
severity: info
must_know: false
sources:
- name: Recent CVEs (CVEFeed mirror of NVD)
  url: https://cvefeed.io/vuln/detail/CVE-2026-111878
cve: CVE-2026-111878
kev: false
---

CVE ID : CVE-2026-111878 Published : Dec. 19, 2026, 8:06 a.m. | 1 hour, 35 minutes ago Description : A mistake in libcurl made it do a Use-After-Free in some circumstances with the libcurl multi interface when tearing down a connection that used an OpenSSL provider.
