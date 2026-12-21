---
layout: default
title: "Media"
permalink: /media/
author_profile: false
excerpt: "Interviews with Sun Yong Kim about US military alliances, dollar dominance, fiscal policy, and global financial markets."

# To add another interview, copy an entry to the top of the list.
interviews:
  - year: "2026"
    title: "US Military Alliances and Dollar Dominance"
    outlet: "Money in the Trap"
    korean_name: "머니인더트랩"
    language: "Korean"
    topic: "How does the US–South Korea alliance affect Korean interest rates and asset prices?"
    watch: "Watch on YouTube"
    url: "https://www.youtube.com/watch?v=0ndm-Re-9jA&t=1s"

  - year: "2023"
    title: "Global Footprint of US Fiscal Policy"
    outlet: "Faculti"
    language: "English"
    topic: "Why do changes in the US fiscal outlook move stock and bond prices around the world?"
    watch: "Watch on Faculti"
    url: "https://faculti.net/global-footprint-of-us-fiscal-policy/"
---

<div id="sk-media" role="main" markdown="0">
  <h1>Media</h1>
  {% for item in page.interviews %}
  <article aria-labelledby="interview-{{ forloop.index }}">
    <time datetime="{{ item.year }}">{{ item.year }}</time>
    <div>
      <h2 id="interview-{{ forloop.index }}">
        <a href="{{ item.url | escape }}" target="_blank" rel="noopener noreferrer">
          <span class="sk-title">{{ item.title | escape }}</span>
          <span class="sk-watch">{{ item.watch | escape }} <svg aria-hidden="true" focusable="false" width="13" height="13" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M3 13 13 3M4 3h9v9"/></svg></span>
        </a>
      </h2>
      <p class="sk-outlet">{{ item.outlet | escape }}{% if item.korean_name %} <span lang="ko">({{ item.korean_name | escape }})</span>{% endif %} <span class="sk-language">Interview in {{ item.language | escape }}</span></p>
      {% if item.topic %}<p class="sk-topic">{{ item.topic | escape }}</p>{% endif %}
    </div>
  </article>
  {% endfor %}
</div>

<style>
/* Only the Media page uses these rules. */
#sk-media {
  --sk-ink:#1d2933; --sk-text:#34414b; --sk-muted:#586573;
  --sk-rule:#d5dce0; --sk-accent:#77263a;
  color:var(--sk-text); max-width:1250px; margin:0 auto;
  padding:clamp(26px,3vw,42px) clamp(22px,4vw,52px) 48px;
  font-size:16px; line-height:1.5;
}
html[data-theme="dark"] #sk-media {
  --sk-ink:#fff; --sk-text:#f2f4f6; --sk-muted:#d4dce2;
  --sk-rule:#858e95; --sk-accent:#ffd1dc;
}
#sk-media :is(article,h1,h2,p) {margin:0; padding:0; border:0; font-size:inherit; line-height:inherit}
#sk-media :is(h1,h2,time) {
  font-family:Georgia,"Times New Roman",serif; color:var(--sk-ink);
  font-weight:400; line-height:1.22;
}
#sk-media h1 {font-size:clamp(33px,3vw,40px); letter-spacing:-.7px; margin-bottom:21px}
#sk-media article {
  display:grid; grid-template-columns:minmax(116px,18%) minmax(0,1fr);
  gap:clamp(32px,4vw,56px); padding:28px 0 30px; border-top:1px solid var(--sk-rule);
}
#sk-media time {font-size:26px; font-variant-numeric:tabular-nums}
#sk-media h2 {font-size:24px; line-height:1.3; text-wrap:balance}
#sk-media h2 a {
  display:flex; align-items:baseline; justify-content:space-between; gap:18px;
  color:var(--sk-accent); text-decoration:none;
}
#sk-media h2 a:hover .sk-title, #sk-media h2 a:hover .sk-watch {text-decoration:underline; text-underline-offset:4px}
#sk-media h2 a:focus-visible {outline:2px solid var(--sk-accent); outline-offset:4px}
#sk-media .sk-watch {
  font:500 15px/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
  white-space:nowrap;
}
#sk-media .sk-watch svg {display:inline-block; vertical-align:-1px; margin-left:1px}
#sk-media .sk-outlet {font-size:15px; margin-top:7px; color:var(--sk-muted)}
#sk-media .sk-language {white-space:nowrap}
#sk-media .sk-language::before {content:"·"; margin:0 8px 0 5px}
#sk-media .sk-topic {margin-top:12px; max-width:76ch; line-height:1.6; text-wrap:pretty}
@media (max-width:850px) {
  #sk-media article {grid-template-columns:75px minmax(0,1fr); gap:20px}
  #sk-media h2 {font-size:22px}
  #sk-media time {font-size:23px}
}
@media (max-width:650px) {
  #sk-media {padding:22px 20px 32px}
  #sk-media h1 {margin-bottom:16px}
  #sk-media article {display:block; padding:20px 0 24px}
  #sk-media time {display:block; line-height:1.45; font-family:inherit; font-size:15px; font-weight:600; color:var(--sk-muted); margin-bottom:8px}
  #sk-media article > div {position:relative; padding-bottom:36px}
  #sk-media h2 a {display:block}
  #sk-media .sk-watch {position:absolute; left:0; bottom:0; padding:4px 0 0}
  #sk-media .sk-topic {margin-top:10px}
}
@media (max-width:440px) {
  #sk-media .sk-language {display:block}
  #sk-media .sk-language::before {content:none}
}
</style>
