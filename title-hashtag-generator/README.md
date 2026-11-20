# Title & Hashtag Generator

Lesson 1 in `learn-to-code`. A tiny tool that makes YouTube / TikTok titles and hashtags for OxStick, Oxdubemm and TikTok.

## How to use it

1. Open `index.html` in any browser — double-click it, no server or install needed.
2. Type your video idea, e.g. `Stickman tries to cook` or `Jason slaps D-Man`.
3. Pick a channel.
4. Click **Generate titles & hashtags**.
5. Click **Copy** next to a title, or **Copy hashtags**, then paste it on YouTube / TikTok.

## What I learned building it

- **HTML** is the structure: the input box, the channel dropdown, the button.
- **CSS** is the styling: fonts, spacing, colours, the grey result box.
- **JavaScript** is the behaviour:
  - `BASE_TAGS` — a list of hashtags that never change, one set per channel.
  - `topicHashtag(topic)` — turns a topic into one hashtag, e.g. `Stickman tries to cook` → `#StickmanTriesCook`.
  - `makeTitles(topic, channel)` — builds 5 titles from templates, different styles for OxStick vs GTA.
  - `generate()` — reads the boxes, calls the functions above, and shows the results.
  - `copyTitle(i)` / `copyTags()` — copy a title or the hashtags to the clipboard.

## Try changing it

- Add a new title template in `makeTitles`.
- Add a channel in the `<select>` in `index.html` and a matching set in `BASE_TAGS`.
- Change the colours in the `<style>` section.
