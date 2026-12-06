---
"react-doctor": patch
---

Speed up repeat scans: projects with HTML or Astro sources (most Vite apps) now replay unchanged files from the per-file lint cache, the cache-path lint passes run concurrently, and files whose cross-file dependencies cannot be fingerprinted no longer repeat the dependency walk on every scan. Diagnostics are unchanged.
