hello, i'm kushal. i obsess over great engineering and design.

when i'm not mulling over code, i brew coffee, click some photos and go for a run.

### right now

i'm building **[morrowcache](https://github.com/kushals256/jevcache)**, so ai apps stop paying for the same answer twice.

it's a local proxy that sits between your app and the model. when a question comes back, in the same words or different ones, or an agent retries a step it already ran, morrowcache answers from its cache and skips the model. anything new goes to your provider as normal.

- a judge model checks that a reworded question really means the same thing before reusing an answer
- if it's unsure, the request just goes to the model
- tool calls are never cached or replayed, so agent actions always actually run
- setup is one line: point your `baseURL` at it

```bash
npx @kushalicious/jevcache@latest start --demo
```

2,200+ downloads on npm so far.

[repo](https://github.com/kushals256/jevcache) · [site](https://morrowcache.vercel.app) · [npm](https://www.npmjs.com/package/@kushalicious/jevcache)

### say hi

find me on x at [@kushaliciously](https://x.com/kushaliciously).

have a nice day!
