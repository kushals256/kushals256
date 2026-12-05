### hello, i'm kushal <img src="assets/me.svg" height="52" align="center"> i obsess over great engineering and design.

### when i'm not mulling over code, i brew <img src="assets/coffee.svg" height="52" align="center"> click some <img src="assets/camera.svg" height="52" align="center"> and go for a run <img src="assets/run.svg" height="52" align="center">

### right now i'm building <a href="https://github.com/kushals256/jevcache"><img src="assets/morrowcache.svg" height="52" align="center"></a> [morrowcache](https://github.com/kushals256/jevcache), so ai apps stop paying for the same answer twice.

```console
$ who is kushal?
  MISS   2,817 ms   asking the model...
  → building morrowcache.

$ who's kushal
  HIT        4 ms   seen this one before. skipped the model.
  → building morrowcache.
```

<sub>that's the whole idea. same question, different words: answered from cache, no model call.</sub>

<a href="https://github.com/kushals256/jevcache"><img src="https://raw.githubusercontent.com/kushals256/jevcache/main/docs/github-social-preview.png" alt="MorrowCache: skip the model when the question is rephrased, retried, or the same" width="100%"></a>

- a judge model checks a reworded question really means the same thing before reusing an answer
- if it's unsure, the request just goes to the model
- tool calls are never cached or replayed, so agent actions always actually run
- setup is one line: point your `baseURL` at it

<a href="https://www.npmjs.com/package/@kushalicious/jevcache"><img src="assets/downloads.png" alt="2,262 downloads on npm" width="100%"></a>

### say hi on <a href="https://x.com/kushaliciously"><img src="assets/x.svg" height="52" align="center"></a> [@kushaliciously](https://x.com/kushaliciously)

have a nice day!
