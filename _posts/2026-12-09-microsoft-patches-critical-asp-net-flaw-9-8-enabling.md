---
title: Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request
date: 2026-12-09 18:09:38 +0000
categories:
- Daily Signal
tags:
- patch
- rce
- security-news
severity: critical
must_know: true
sources:
- name: The Hacker News
  url: https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html
cve: CVE-2026-142748
cvss: 9.8
epss: 0.092
kev: true
---

A critical vulnerability in classic ASP.NET, the web framework that runs on the .NET Framework, allows attackers to run code without logging in on unpatched Internet Information Services (IIS) servers that have ASP.NET enabled. Microsoft fixed the flaw, tracked as CVE-2026-142748 and called NemesIIS, in yesterday's monthly security updates. The researchers have since published full technical
