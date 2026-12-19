---
title: Concurrency in the Linux IP stack using RSS and IP fragmentation
date: 2026-12-19 10:12:59 +0000
categories:
- Threat Research
tags:
- linux
- security-news
- advisory
severity: critical
must_know: false
sources:
- name: Google Project Zero
  url: https://projectzero.google/2026/12/linux-ip-concurrency.html
cve: CVE-2026-98432
cvss: 9.8
epss: 0.004
kev: false
---

The recent Linux kernel TCP race condition CVE-2026-98432 can be triggered through concurrent processing of incoming packets associated with a single TCP connection. The main publicly-discussed approach to trigger such concurrent processing is Multipath TCP. This post describes an alternate way to cause such concurrent processing through the interaction of Receive-Side Scaling and IP fragmentation.
