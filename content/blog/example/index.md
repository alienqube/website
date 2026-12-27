+++
title = "Example post"
date = 2026-12-15
description = "One-sentence summary, used for search engines and link previews."
authors = ["alienqube"] # no "@" on the example post
draft = true # drafts only show with `zola serve --drafts`

# Optional settings, remove the # to use them:
# updated = 2026-12-20            # date of a later revision
# authors = ["Someone else"]      # only if not the default author from config.toml
# slug = "short-url"              # URL becomes /blog/short-url/ instead of the folder name
+++

This post is a cheat sheet: open this file next to the preview (`zola serve --drafts`) to see what each bit of Markdown turns into.

**Starting a new post:** copy this whole folder (`content/blog/example/`) to `content/blog/<post-name>/`, delete everything below the `+++` header, and remove `draft = true` when it's ready. The folder name becomes the URL: `/blog/<post-name>/`. Any files you put in the folder (images, videos, audio) are published next to the post.

## Text

Normal paragraphs are just lines of text. Leave an empty line between paragraphs.

**Bold**, *italic*, ~~strikethrough~~, `inline code`, and keyboard keys like <kbd>Ctrl</kbd> + <kbd>C</kbd>.

A footnote goes like this.[^source] The note itself can be written anywhere in the file and is shown at the bottom.

[^source]: Footnotes are handy for sources.

---

Three dashes on their own line (above) make a horizontal divider.

## Headings

`## Heading` for sections, `### Heading` for sub-sections. Don't use a single `#`: the post title is already the page's main heading.

### A sub-section

Every heading gets an id made from its text, so you can link to it: [jump to Images](#images).

## Links

- Another website: [Codeberg](https://codeberg.org)
- A page on this site: [Contact](@/contact.md). The `@/` path points to a file in `content/`, and the build fails if the file doesn't exist, so these links can't silently break.
- Another post: `[My other post](@/blog/<post-name>/index.md)`
- A file you put in the post folder: [download the example image](tux.svg)

## Lists

- Bullet point
- Another one
  - Indent with two spaces for a nested point

1. Numbered list
2. Second step
3. Third step

- [x] Checklist item, done
- [ ] Checklist item, not done

## Quotes and callouts

> A normal quote.

> [!NOTE]
> Extra information the reader might want to know.

> [!TIP]
> A helpful suggestion.

> [!IMPORTANT]
> Something the reader needs to know.

> [!WARNING]
> Something that could go wrong, like losing data.

> [!CAUTION]
> Something dangerous, like a command that can't be undone.

## Code

A code block: three backticks plus the language name.

```bash
# comment
sudo pacman -S firefox
echo "done" > /dev/null
```

Some other language names: `python`, `rust`, `c`, `js`, `html`, `css`, `toml`, `json`, `yaml`, `nix`, `diff`. Use `text` for no highlighting. A misspelled language name doesn't stop the build; the block just shows without colors, so check the preview.

Readers can copy a whole block without JavaScript: one click selects all of it, then <kbd>Ctrl</kbd> + <kbd>C</kbd>. The colors come from the `gruvbox-dark-medium` theme set in `config.toml`.

Line numbers and highlighted lines (blocks with line numbers select normally, so readers can copy part of them; the numbers are never copied):

```python,linenos,hl_lines=2
def greet(name):
    return f"Hello, {name}!"   # this line is highlighted

print(greet("world"))
```

## Tables

| Browser         | Engine  | Recommended |
|-----------------|---------|:-----------:|
| Firefox         | Gecko   | ✅          |
| LibreWolf       | Gecko   | ✅          |
| Brave           | Chromium| ❌          |

The colons in `|:---:|` centre a column; `|---:|` aligns it right.

## Images

Put the image file in the post's folder, then:

![Tux, the Linux penguin](tux.svg)

The text in `[...]` is the alt text: describe the image for people who can't see it.

With a caption underneath, use HTML:

<figure>
  <img src="tux.svg" alt="Tux, the Linux penguin" width="120">
  <figcaption>Tux, shrunk to 120px wide with the width attribute.</figcaption>
</figure>

Images shared between posts can live in `static/img/` and be used with a leading `/`, like the profile picture: `![alt](/img/profile.jpg)`.

![The profile picture](/img/profile.jpg)

## Videos

Put the video file in the post's folder (`.mp4` or `.webm`), then:

```html
<video controls preload="metadata" src="demo.mp4"></video>
```

Add `poster="demo-thumbnail.jpg"` to show an image before it plays. Avoid embedding YouTube: it loads Google's trackers for every reader. Link to the video instead, or upload it to [PeerTube](https://joinpeertube.org).

## Audio

Same idea, with `.mp3`, `.ogg` or `.opus` files:

```html
<audio controls preload="metadata" src="interview.mp3"></audio>
```

## Icons

The SVG icons in `static/icons/` are black, so add `class="mono"` to turn them white:

<img class="mono" src="/icons/linux.svg" alt="Linux" width="32" height="32">
<img class="mono" src="/icons/gnu.svg" alt="GNU" width="32" height="32">
<img class="mono" src="/icons/codeberg.svg" alt="Codeberg" width="32" height="32">

```html
<img class="mono" src="/icons/linux.svg" alt="Linux" width="32" height="32">
```

For new icons, [Lucide](https://lucide.dev) has thousands that match the share and download icons on this site, and [Simple Icons](https://simpleicons.org) has brand logos. Add new ones to `static/icons/`.

## Collapsible sections

<details>
<summary>Click to expand</summary>

Hidden content goes here, for long command output or optional steps. Leave an empty line after `<summary>` so Markdown still works inside.

</details>
