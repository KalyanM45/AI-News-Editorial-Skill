# AI-News-Editorial-Skill

A [Claude Code](https://claude.com/claude-code) skill that researches the last 24 hours of AI
news, picks the 6-10 most important stories, and writes each one as a short, sourced news
article on 2-4 slides, ready to post as a numbered X thread (1/10, 2/10 …) and on Reddit.

It is used for the daily posts of **pip install AI** on X ([@pipinstallai](https://x.com/pipinstallai)).

## What it does

1. **Researches wide:** lab blogs, Hugging Face, Hacker News, GitHub, arXiv, and the day's
   big AI news worldwide (policy, hearings, funding, markets, chips, security).
2. **Picks and ranks** 6-10 stories by importance, and reads every primary source in full.
3. **Writes like a newsroom:** a lede, a nut graf, the inverted pyramid, "said" attribution,
   quotes only for the strong lines, and unverified claims stated once. Every claim is sourced.
4. **Designs the slides:** 2160x2700 images, a licensed photo or logo on each story's first
   slide (with credit), a "Why it matters" box, and a `pip install AI` footer.
5. **Writes the captions:** one X post per story (≤ 280 characters, numbered `k/N`), alt text
   for every image, and a Reddit post with every source link.

It never posts or publishes anything; you post by hand.

## Install

Copy this folder into your Claude Code skills folder:

```bash
git clone https://github.com/KalyanM45/AI-News-Editorial-Skill.git ~/.claude/skills/ai-carousel
```

Then ask Claude Code for "today's AI news carousel" (or a daily AI digest).

**Needs:** Python 3 with Pillow, Google Chrome or Microsoft Edge (headless rendering), and
Bash (Git Bash on Windows). Set the output folder in `SKILL.md` ("Store").

## Files

```
SKILL.md                      the workflow Claude follows
references/
  sources.md                  where to look, image licence rules, research log template
  writing.md                  how to write the stories (news-writing rules, layout, voice)
  posting.md                  X thread and Reddit caption rules
assets/
  build.py                    stories.json -> slides page (HTML) + posts_map.txt
  style.css                   the slide design
  render.sh                   screenshots the slides -> slides/ and post-images/<post>-<slide>.png
  check.py                    flags overflow, big empty gaps and images over 5 MB
  captions.py                 captions.json -> captions/x.txt, checks the 280-character limit
  stories.example.json        a worked example of two stories
  captions.example.json       a worked example of their captions
```

## A day's output

```
2026-12-04/
├── research.md       sources checked, stories picked and dropped, facts with links
├── stories.json      the stories (the source for the slides)
├── captions.json     post text, links and alt text
├── images/           logos and licensed photos
├── posts_map.txt     which slides belong to which story
├── slides/           01.png … in order
├── post-images/      1-1.png, 1-2.png, 2-1.png … ready to attach to each post
└── captions/
    ├── x.txt         the X thread, post by post, with alt text
    └── reddit.md     the Reddit post
```

## Build by hand

```bash
K=~/.claude/skills/ai-carousel/assets
D=/path/to/ai-digest/2026-12-04
python "$K/build.py" "$D"      # stories.json -> slides page
bash   "$K/render.sh" "$D"     # -> slides/ and post-images/
python "$K/check.py" "$D"      # layout and size checks
python "$K/captions.py" "$D"   # -> captions/x.txt
```
