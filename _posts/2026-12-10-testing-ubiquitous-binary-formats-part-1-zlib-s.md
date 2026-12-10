---
title: 'Testing ubiquitous binary formats, Part 1: zlib(s)'
date: 2026-12-10 19:57:24 +0000
categories:
- Threat Research
tags:
- security-news
- advisory
- watchlist
severity: info
must_know: false
sources:
- name: Google Project Zero
  url: https://projectzero.google/2026/12/ubiquitous-binary-zlib.html
---

Some of the most ubiquitous attack surfaces are in complex low-level binary parsers - like compression libraries and media decoders - that are tedious to manually audit and test. Over the past few years, I have spent a lot of time manually auditing and using LLMs to audit these codebases.
