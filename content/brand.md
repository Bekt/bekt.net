---
title: Brand
type: page
url: /brand/
sidebar: false
---

<style>
.spec-label { font: 0.8rem/1.5 Helvetica, Arial, sans-serif; color: #5e5e5e; text-transform: uppercase; border-top: 1px solid #ccc; padding-top: 8px; margin-top: 48px; }
.slide { aspect-ratio: 16 / 9; container-type: inline-size; border: 1px solid #ccc; margin: 16px 0; }
.slide > div { height: 100%; box-sizing: border-box; padding: 6cqw; }
.slide .t { font-size: 4.17cqw; line-height: 1.3; margin: 0 0 3cqw; }
.slide .b { font-size: 2.08cqw; line-height: 1.6; margin: 0 0 2cqw; }
.slide .c { font: 1.46cqw/1.5 Helvetica, Arial, sans-serif; margin: 0; }
.slide.title > div { background: #184466; color: #fff; display: flex; flex-direction: column; justify-content: center; }
.slide.title .c { color: #F0DE41; }
#content main ul { list-style: disc; margin-left: 24px; }
#content main ul.swatches { display: flex; flex-wrap: wrap; gap: 16px; list-style: none; margin: 16px 0; }
.swatches li { font: 0.8rem/1.5 Helvetica, Arial, sans-serif; }
.swatches span { display: block; width: 96px; height: 56px; border: 1px solid #ccc; }
</style>

# Kanat Bekt: brand guidelines

[Home](/) · [Download DESIGN.md](/DESIGN.md)

{{< design >}}

<p class="spec-label">Headings · Merriweather 400</p>

# Heading 1: Page title
## Heading 2: Section title
### Heading 3: Subsection title
#### Heading 4: A smaller detail

<p class="spec-label">Body · Merriweather 1rem / 1.7</p>

Body text is set for comfortable reading, with enough space between lines to keep
long paragraphs easy to follow. Here is **bold at 700**, *italic*, ***bold italic***,
a [link](#) and `inline code`.

The quick brown fox jumps over the lazy dog. 0123456789 &amp; @ # % “quotes” — dashes.

- A short list item
- Another one, with a number: 1,024

<p class="spec-label">Quote</p>

> Simple things should be simple, and the important part should be easy to find.

<p class="spec-label">Code · Source Code Pro</p>

```bash
$ run example \
  --name "hello" \
  --path $HOME/project \
  --verbose   # 0O 1lI {} [] ()
```

<p class="spec-label">Labels and captions · Helvetica / Arial</p>
<p style="font-family: Helvetica, Arial, sans-serif">Home · About · 1 Jan 2030</p>

<p class="spec-label">Slides · 40pt title, 20pt body, 14pt caption (to scale)</p>
<div class="slide title"><div><p class="t">Presentation title</p><p class="b">A short subtitle</p><p class="c">Kanat Bekt</p></div></div>
<div class="slide"><div><p class="t">One idea per slide</p><p class="b">Text is left aligned, and the heading stays at regular weight. <strong>Bold</strong> marks the one thing to remember.</p><p class="c">Caption at the 14pt minimum</p></div></div>
