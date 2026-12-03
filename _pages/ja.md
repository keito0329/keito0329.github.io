---
permalink: /ja/
lang: ja
alternate_en: /
alternate_ja: /ja/
seo_title: "神崎恵土 (Keito Kozaki)"
description: "神崎恵土 (Keito Kozaki)。北海道大学 メディアダイナミクス研究室 修士課程。推薦システム、特にモデル内部やデータセットの解釈に取り組んでいます。"
author_profile: false
---

{% include base_path %}

<!-- Japanese version of the front page. It renders the same includes as
     _pages/about.md with lang="ja", so news, awards, education and experience
     only have to be written once, in the files under _data/. -->

<div class="home-intro">
  <div class="home-intro__photo">
    <img src="{{ site.author.avatar | prepend: '/images/' | prepend: base_path }}" alt="{{ site.author.name_ja | default: site.author.name }}" fetchpriority="high" />
  </div>
  <div class="home-intro__body">
    {%- comment %}
      The reading is set as ruby over each part of the name separately, so that
      こうざき sits over 神崎 and けいと over 恵土 rather than the whole reading
      being centred over the whole name. The <rp> parentheses are the fallback
      for anything that cannot render ruby. Without name_kana the name is
      printed plain.
    {% endcomment -%}
    {%- assign name_parts = site.author.name_ja | default: site.author.name | split: " " -%}
    {%- assign kana_parts = site.author.name_kana | split: " " -%}
    <h1 class="home-intro__name">
      {%- if site.author.name_kana -%}
        <ruby>
          {%- for part in name_parts -%}
            {{ part }}<rp>（</rp><rt>{{ kana_parts[forloop.index0] }}</rt><rp>）</rp>
            {%- comment %}
              A literal space here would be stripped by the compress layout, and
              a non-breaking space also keeps the surname and given name on the
              same line.
            {% endcomment -%}
            {%- unless forloop.last %}&#160;{% endunless -%}
          {%- endfor -%}
        </ruby>
      {%- else -%}
        {{ site.author.name_ja | default: site.author.name }}
      {%- endif -%}
    </h1>
    <p class="home-intro__alt-name" lang="en">{{ site.author.name }}</p>
    <p class="home-intro__affiliation">{{ site.author.employer_ja | default: site.author.employer }}</p>
    <ul class="home-intro__links">
      {% if site.author.email %}<li><a href="mailto:{{ site.author.email }}">メール</a></li>{% endif %}
      {% if site.author.googlescholar %}<li><a href="{{ site.author.googlescholar }}">Google Scholar</a></li>{% endif %}
      {% if site.author.orcid %}<li><a href="{{ site.author.orcid }}">ORCID</a></li>{% endif %}
      {% if site.author.github %}<li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>{% endif %}
      {% if site.author.twitter %}<li><a href="https://x.com/{{ site.author.twitter }}">X</a></li>{% endif %}
      {% if site.author.linkedin %}<li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a></li>{% endif %}
      <li><a href="{{ base_path }}/cv/">CV</a></li>
    </ul>
  </div>
</div>

<!-- Each Japanese paragraph is kept on one source line. A line break inside a
     paragraph becomes a real space in the rendered text, which is invisible
     between English words but shows up as a gap mid-sentence in Japanese, so
     do not re-wrap these. -->

北海道大学 大学院情報科学院 メディアダイナミクス研究室の修士1年です。推薦システム、特にモデル内部やデータセットの解釈に興味があります。また近年は人を模倣したデジタルツインの研究にも興味があります。

共同研究やディスカッションのお誘いを歓迎しています。研究内容に関心を持っていただけましたら、お気軽に[メール]({{ site.author.email | prepend: 'mailto:' }})でご連絡ください。
{: .home-intro__contact}

<div class="home-section" id="news">
  <h2 class="home-section__title">お知らせ<span class="home-section__hint">scroll &darr;</span></h2>
  {% include home/news-feed.html lang="ja" %}
</div>

<div class="home-section" id="publications">
  <h2 class="home-section__title">業績</h2>
  {% include home/publication-list.html lang="ja" domestic=true %}
</div>

<div class="home-section" id="articles">
  <h2 class="home-section__title">寄稿</h2>
  {% include home/media-list.html entries=site.data.articles lang="ja" %}
</div>

<div class="home-section" id="media">
  <h2 class="home-section__title">紹介記事</h2>
  {% include home/media-list.html lang="ja" %}
</div>

<div class="home-section" id="awards">
  <h2 class="home-section__title">受賞</h2>
  {% include home/award-list.html lang="ja" %}
</div>

<div class="home-section" id="scholarships">
  <h2 class="home-section__title">奨学金</h2>
  {% include home/grant-list.html lang="ja" %}
</div>

<div class="home-section" id="education">
  <h2 class="home-section__title">学歴</h2>
  {% include home/entry-list.html entries=site.data.education lang="ja" %}
</div>

<div class="home-section" id="experience">
  <h2 class="home-section__title">職歴</h2>
  {% include home/entry-list.html entries=site.data.experience lang="ja" %}
</div>
