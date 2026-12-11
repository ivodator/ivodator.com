# ivodator.com

My personal site. Everything lives here on GitHub, and GitHub Pages publishes it to ivodator.com. Save a file here and the site updates by itself in a minute or two.

## Where things go

| What you're adding | Which folder | File name |
|---|---|---|
| **A thought** (something you wrote: an idea, a lesson, an opinion) | `_posts` | `2026-12-11-short-name.md` (date first, then a short name with dashes) |
| **Work** (something you did: a project, a role, a result) | `_work` | `short-name.md` |

Quick test: if it's mainly words you're thinking through, it's a **thought**. If it's something you made or did, with a role, a year and a result, it's **work**.

## Writing a thought

1. Open `_templates/thought.md` and copy everything in it.
2. Go to the `_posts` folder, click **Add file → Create new file**.
3. Name it with today's date first, like `2026-12-11-why-demos-fail.md`.
4. Paste, change the title, write.
5. When it's ready to go live, change `published: false` to `published: true`.
6. Click **Commit changes**. It's live in about a minute.

## Adding work

Same steps, using `_templates/work.md`, saved in the `_work` folder. Fill in each line after the colon. Leave a line out if it doesn't apply.

## Hiding something

Change `published: true` back to `published: false` and commit. It disappears from the site. Nothing is deleted.

## Good to know

- The **Thoughts** and **Work** sections stay hidden on the home page until at least one item in them is published.
- Thoughts are listed newest first, by the date in the file name.
- Work is ordered by `year`, newest first.
- If a line in the top section has a colon `:` in your own words, put that whole text in "double quotes".
- The look comes from `style.css`. You don't need to touch it to write.
- `_work/ideafridge.md` is a draft, hidden for now. Fill in the result and link, then publish it.
