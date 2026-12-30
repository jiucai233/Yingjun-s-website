---
layout: page
title: "Departmental Official Website: Hybrid Search and Content Backend"
description: Bilingual (KO/EN) department website with a hybrid search engine — multilingual-e5 embeddings fused with MySQL full-text search via Reciprocal Rank Fusion
importance: 9
category: other
short_title: "Department Website"
tags: ["Next.js", "Hybrid search", "MySQL"]
card_img: assets/img/aie-website.jpg
---

<div class="live-site">
  <div class="live-site-bar">
    <span class="live-site-dots"><i></i><i></i><i></i></span>
    <a href="https://aie.yonsei.ac.kr" target="_blank" rel="noopener">aie.yonsei.ac.kr <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
  </div>
  <div class="live-site-frame">
    <iframe src="https://aie.yonsei.ac.kr" title="Yonsei Applied Information Engineering website (live)" loading="lazy" referrerpolicy="no-referrer"></iframe>
    <img src="{{ '/assets/img/aie-website.jpg' | relative_url }}" alt="aie.yonsei.ac.kr homepage" class="live-site-fallback">
  </div>
</div>

<style>
  .live-site { border: 1px solid var(--global-divider-color); border-radius: 10px; overflow: hidden; margin: 0 0 2rem; }
  .live-site-bar { display: flex; align-items: center; gap: .75rem; padding: .45rem .8rem; background: var(--global-card-bg-color, rgba(127,127,127,.08)); border-bottom: 1px solid var(--global-divider-color); font-size: .85rem; }
  .live-site-dots { display: inline-flex; gap: 6px; }
  .live-site-dots i { width: 10px; height: 10px; border-radius: 50%; background: #d0d0d0; display: block; }
  .live-site-bar a { margin-left: auto; margin-right: auto; }
  .live-site-frame { position: relative; aspect-ratio: 16 / 10; overflow: hidden; }
  .live-site-frame iframe { position: absolute; top: 0; left: 0; width: 1440px; height: 900px; border: 0; transform-origin: 0 0; background: #fff; z-index: 1; }
  .live-site-fallback { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: top; }
</style>

<script>
  (function () {
    var box = document.querySelector(".live-site-frame");
    if (!box) return;
    var frame = box.querySelector("iframe");
    function fit() { frame.style.transform = "scale(" + box.clientWidth / 1440 + ")"; }
    fit();
    window.addEventListener("resize", fit);
  })();
</script>

## Background

Full-stack development of the department's official website, now live at [aie.yonsei.ac.kr](https://aie.yonsei.ac.kr) (2025 – 2026): a Next.js frontend with a Node.js / MySQL backend, covering content management, search and deployment.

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
