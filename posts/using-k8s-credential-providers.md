---
title: Using the Kubernetes Credential Providers API
date: 2025-11-19
author: Daniel Feather
tags:
  - Guide
---

In this article I will go over how you can utilise the [Traefik](https://traefik.io) [`forwardAuth`](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/) middleware to protect your sites from unauthorised access. This can be an alternative to using something like [Cloudflare Access](https://www.cloudflare.com/en-gb/zero-trust/products/access/).

<!--more-->