---
layout: page
title: "BrainConnect MCP Server"
description: Sole author of the MCP server that lets ChatGPT and Claude drive expert search and interview scheduling on BrainConnect — contract development, shipped and live
category: other
importance: 8
short_title: "BrainConnect · MCP Server"
stat: "10"
stat_label: "MCP tools"
tags: ["MCP", "OAuth 2.1", "Contract"]
card_icon: "fa-solid fa-plug"
---

**[brainconnect.ai](https://brainconnect.ai/)** · Contract development (2026) · Sole author of the MCP server · Shipped and live

## Overview

BrainConnect is a Korean expert-network platform for market research, industry analysis and due diligence. I built its MCP connector so external LLM clients (ChatGPT, Claude) can search experts and handle interview requests from inside a chat.

## What I Built

- **10 MCP tools** for expert search and interview scheduling. Tool calls dispatch in-process to the platform's existing route handlers, behind an allowlist.
- **Confirmation gates:** the model cannot confirm an interview or change contact details without the user's approval.
- **OAuth 2.1 authorization server** for signing users in from the LLM client.
- **Faster profile enrichment:** batched and cached the LLM enrichment calls, cutting per-profile latency to under a second.

## Tech Stack

**Model Context Protocol (MCP) · OAuth 2.1 · LLM tool calling**
