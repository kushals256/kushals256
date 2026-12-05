<img src="assets/header.png" alt="Hi, I'm Kushal. I'm building MorrowCache." width="100%" />

### What I'm building

AI apps pay for the same answer over and over. Users ask the same question in different words, and agents retry steps they have already run. Each time, the model is called again.

**[MorrowCache](https://github.com/kushals256/jevcache)** is a local proxy for OpenAI-compatible APIs that checks whether a question has already been answered before it reaches the model.

- **Already answered:** the stored answer comes back straight away and the model is skipped.
- **Reworded:** a judge model confirms the new question means the same thing before the stored answer is reused.
- **New or uncertain:** the request goes to your provider exactly as it would without MorrowCache.

Tool calls are never cached or replayed, so agent actions always actually run. Setup is one change: point your client's `baseURL` at MorrowCache.

<a href="https://github.com/kushals256/jevcache"><img src="https://raw.githubusercontent.com/kushals256/jevcache/main/docs/github-social-preview.png" alt="MorrowCache in a terminal: a rephrased question is answered from the cache in 423 ms" width="100%" /></a>

```bash
npx @kushalicious/jevcache@latest start --demo
```

[Website](https://morrowcache.vercel.app) · [Repository](https://github.com/kushals256/jevcache) · [npm](https://www.npmjs.com/package/@kushalicious/jevcache)

<img src="assets/downloads.png" alt="2,262 downloads on npm" width="100%" />

### Get in touch

If you'd like to talk, reach out to me on X: [@kushaliciously](https://x.com/kushaliciously).
