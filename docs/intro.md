# Technical writing portfolio

Every sample here was built hands-on, on a real system.
I tested the Open Library and Europeana APIs live, in Postman and Python, 
and documented edge cases their official docs don't cover.
The case study shows how I got my tablet's rear camera working on Linux.
My Fedora tutorial rewrite is live on Fedora Docs, 
and the DITA sample shows the same tutorial as structured topics.

---

## Samples

### Case study — Linux kernel

[Rear camera on the Dell Latitude 7320 Detachable](./case-study-linux-camera/linux-camera-case-study)

I found what powers the camera, proved each value with a control test, 
and sent two driver fixes that are now in kernel review. 
The full investigation log and the patches are linked.


---

### Open source — Fedora Docs

[Rewriting Fedora's Copr publishing tutorial](./open-source-fedora/fedora-copr-rewrite)

A Fedora Quick Docs tutorial broke when its demo repository went offline.
I rewrote it to stand on its own, tested every step on a clean Fedora 45 system,
and Fedora merged it.

---

### DITA sample — Fedora Copr

[The Copr tutorial as DITA 1.3 topics](./dita-fedora-copr/dita-copr-sample)

My own tutorial, restructured into concept, task, and reference topics
with a map, keys, and conrefs. Every change is validated and built to HTML
and PDF automatically.

---

### Getting started guide

[Getting started with the Open Library API](./getting-started-open-library/open-library-guide)

A first guide for developers. It covers search, fetching works and looking up authors.
It also shows how the API handles author names in different languages and data that comes back in mixed formats.
Documented by testing every endpoint live in Postman.

---

### Tutorial + API reference

[Build a command-line search tool with the Europeana API](./tutorial-europeana/europeana-tutorial)  
[Europeana Search API quick reference](./tutorial-europeana/tutorial-reference)

This is a complete Python tutorial with working, tested code. 
It covers authentication, search, multilingual data parsing, 
and reusability filtering. It's paired with a full API reference 
for the Search endpoint.

---

### Concept doc

[Understanding rights and licensing in open data APIs](./concept-rights-licensing/rights-licensing)

An explanation of how rights layer across museum and library APIs,
and why a single item can carry multiple licenses. Illustrated with
an original diagram and backed by live testing of the Europeana and
Open Library APIs.