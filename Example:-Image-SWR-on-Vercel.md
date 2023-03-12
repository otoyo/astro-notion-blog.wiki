If you want to refresh images by using SWR on Vercel, you can refer the commits in the following branch.

- [example/swr-on-vercel](https://github.com/otoyo/astro-notion-blog/commits/example/swr-on-vercel)

Note that you need to add `export const prerender = true` to all other pages except `srg/pages/api/blocks/[id].json.ts`.