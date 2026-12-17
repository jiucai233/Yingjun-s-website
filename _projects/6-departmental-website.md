---
layout: page
title: "Departmental Official Website: Hybrid Search and Content Backend"
description: Bilingual (KO/EN) department website with a hybrid search engine — multilingual-e5 embeddings fused with MySQL full-text search via Reciprocal Rank Fusion
importance: 9
category: other
short_title: "Department Website"
tags: ["Next.js", "Hybrid search", "MySQL"]
card_icon: "fa-solid fa-building-columns"
---

## Background

Full-stack development of the department's official website (2025 – 2026): a Next.js frontend with a Node.js / MySQL backend, covering content management, search and deployment.

## Hybrid Search

- **Bilingual (Korean / English) search** that fuses two rankers with **Reciprocal Rank Fusion**:
  - semantic search with on-device **multilingual-e5** embeddings;
  - keyword search with **MySQL ngram FULLTEXT** indexes.
- A **Puppeteer crawler** renders the single-page-app routes and feeds them into the index, so dynamically rendered pages are searchable too.

## Content Backend & Deployment

- **CRUD content management** for department posts and pages.
- **Deployment** managed with PM2 for service stability.

## Tech Stack

**Next.js · React · Node.js · MySQL · multilingual-e5 · Puppeteer · PM2**
