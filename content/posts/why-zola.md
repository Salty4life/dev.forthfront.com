+++
title = "Why I Switched to Zola"
date = 2024-03-10
description = "A quick tour of why Zola is my favourite static site generator right now — fast, simple, and written in Rust."
[taxonomies]
tags = ["tech", "design"]
+++

I've used most of the popular static site generators at this point: Jekyll, Hugo, Gatsby, Eleventy, Astro. They all work. Some of them work really well. But Zola is the one I keep coming back to.

## What is Zola?

Zola is a static site generator written in Rust. You give it Markdown content and Tera templates, it gives you a static site. That's mostly it.

## Why it works for me

**It's a single binary.** No npm install, no gem install, no fighting with dependency trees. You download one file, add it to your PATH, and you're done. This sounds like a minor thing until you've spent an afternoon debugging why Jekyll won't run on a new machine.

**It's fast.** Not "fast for a JavaScript tool" fast. Actually fast. Rebuild times are measured in milliseconds.

**The template language is sane.** Tera is inspired by Jinja2 and Django templates. If you've used either, you'll feel at home immediately.

**Taxonomies are built in.** Tags and categories work out of the box without plugins. You just declare them in `config.toml`.

## The trade-offs

The ecosystem is smaller. There are fewer themes and less community content than Hugo or Eleventy. If you want to drop in a pre-built theme and call it a day, Hugo is probably the better pick.

But if you're building something custom and want a tool that gets out of your way? Zola is excellent.

```toml
# config.toml
base_url = "https://example.com"
compile_sass = true

[taxonomies]
tags = [{name = "tags", feed = false}]
```

That's your whole config for a blog with tags. Hard to argue with that.
