---
layout: post
title: "A simple checklist for a static site"
date: 2026-12-02 09:45:00 +0000
categories: web development
permalink: /blog/2026/12/02/a-simple-checklist-for-a-static-site/
---

Static sites are a good fit for content that does not need to be assembled from a database on every request. Before publishing, a short checklist can prevent common surprises.

- **Check the base URL.** Projects hosted beneath a repository path may need a base URL configured so links and assets resolve correctly.
- **Build locally.** A local build catches malformed front matter and configuration errors before deployment.
- **Use descriptive links.** Link text should tell readers where a link goes.
- **Test small screens.** Make sure headings, navigation, and long code or URLs do not overflow.
- **Confirm the published source.** Verify that the hosting service is building the branch and directory you expect.

A little verification goes a long way: a successful build is useful, but checking the actual published page confirms the complete path from source to site.
