## Hi, I'm Kushal.

I'm building **[MorrowCache](https://github.com/kushals256/jevcache)**, a cache that lets AI apps skip the model when they already know the answer.

<a href="https://github.com/kushals256/jevcache"><img src="https://raw.githubusercontent.com/kushals256/jevcache/main/docs/github-social-preview.png" alt="MorrowCache: a local cache that skips the model on repeated and reworded questions" width="100%" /></a>

### What it does

AI apps pay for the same answer over and over. Users ask the same question in different words, and agents retry steps they have already run. Each time, the model is called again.

MorrowCache is a local proxy for OpenAI-compatible APIs. Before a request reaches the model, it checks whether that question has already been answered.

- **Already answered:** the stored answer comes back straight away and the model is skipped.
- **Reworded:** a judge model confirms the new question means the same thing before the stored answer is reused.
- **New or uncertain:** the request goes to your provider exactly as it would without MorrowCache.

Tool calls are never cached or replayed, so agent actions always actually run. Setup is one change: point your client's `baseURL` at MorrowCache.

| Request | Result | Time |
| --- | --- | --- |
| "Explain mutexes simply please" | Model called, answer stored | 3,244 ms |
| "Please explain mutexes simply" | Model skipped, same answer | 394 ms |

```bash
npx @kushalicious/jevcache@latest start --demo
```

MorrowCache has passed **2,200 downloads** on npm.

[Website](https://morrowcache.vercel.app) · [Repository](https://github.com/kushals256/jevcache) · [npm](https://www.npmjs.com/package/@kushalicious/jevcache)

### Get in touch

If you'd like to talk, reach out to me on X: [@kushaliciously](https://x.com/kushaliciously).
