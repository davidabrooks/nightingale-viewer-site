---
layout: default
title: Home
---

<section class="hero">
  <div class="container">
    <span class="hero-eyebrow">In Active Development</span>
    <h1>Second Life, rendered in Unreal Engine 5.</h1>
    <p class="hero-subtitle">
      Nightingale Viewer is an independent desktop Second Life viewer pairing a clean C# LibreMetaverse bridge with a native Unreal Engine 5 client — built for faithful world compatibility and modern lighting, skies, water, and materials.
    </p>
    <div class="hero-actions">
      <a class="button button-primary" href="{{ '/blog/' | relative_url }}">Read the Dev Blog</a>
      {% assign latest = site.posts.first %}
      {% if latest %}
      <a class="button button-ghost" href="{{ latest.url | relative_url }}">Latest: Week {{ latest.week }} &rarr;</a>
      {% endif %}
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-header">
      <h2>What Makes Nightingale Different</h2>
    </div>
    <div class="feature-grid">
      <div class="feature-card">
        <h3>Two Visual Modes</h3>
        <p>Choose between the <strong>Firestorm Look</strong> — carefully calibrated for visual parity across skies, clouds, water, terrain, shine, and exposure — and <strong>Best Unreal</strong>, which lets Unreal Engine 5's native lighting and atmosphere shine.</p>
      </div>
      <div class="feature-card">
        <h3>Clean Split Architecture</h3>
        <p>A headless C# bridge built on LibreMetaverse handles Second Life networking, asset decoding, and disk caching, while the Unreal Engine 5 C++ client stays focused on rendering and UI.</p>
      </div>
      <div class="feature-card">
        <h3>Deep World Fidelity</h3>
        <p>From EEP shared environments, stars, moonlight, and layered clouds to PBR/glTF materials, classic Blinn-Phong maps, sculpted prims, particles, flexible prims, and local projector lights.</p>
      </div>
      <div class="feature-card">
        <h3>Measured &amp; Transparent</h3>
        <p>Every major visual change is tested against controlled OpenSimulator reference scenes and documented week by week in our development blog.</p>
      </div>
      <div class="feature-card">
        <h3>Agent-Assisted, Independently Reviewed</h3>
        <p>Nightingale is built with AI coding agents under the project owner's direction. Over December, the process grew from a single agent into collaboration between agents on different AI platforms, and then into a tiered cross-platform code-review workflow — a story the dev blog follows week by week.</p>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-header">
      <h2>Latest from the Dev Blog</h2>
      <a href="{{ '/blog/' | relative_url }}">View all {{ site.posts | size }} weeks &rarr;</a>
    </div>
    <div class="post-list">
      {% for post in site.posts limit:3 %}
      <a class="post-card" href="{{ post.url | relative_url }}">
        <div class="post-meta">
          {% if post.week %}<span class="week-badge">Week {{ post.week }}</span>{% endif %}
          <span>{{ post.date_range }}</span>
        </div>
        <h3>{{ post.title }}</h3>
        <p>{{ post.summary }}</p>
      </a>
      {% endfor %}
    </div>
  </div>
</section>
