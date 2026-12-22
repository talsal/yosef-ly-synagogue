## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Project rules

- The repo is public and the site is static. Don't add a backend.
- Never commit full names. Store given name plus surname initial (e.g. "ישראל י׳"); single-word names stay as given; seating data uses unique-prefix truncation.
- Don't add online aliyot sales; the aliyot pages only record results.
- Shabbat times follow the printed Modi'in luach in `src/data/modiinLuach.ts`. It ends in September 2027, so the next year's table must be added before then.
- Weekday mincha follows the gabbai's rule, documented in `src/lib/weekdayMincha.ts`. When relayed a new time rule, check the result against the gabbai's published time.
