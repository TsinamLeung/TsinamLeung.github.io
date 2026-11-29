---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

## Incoming publication

### The Sketch Grammar of Malaysian Lui Chiew (Leizhou Min)

**MA thesis in progress · Not yet submitted**<br>
National University of Singapore · 2027 · Supervisor: Nala Lee

My MA research documents Malaysian Lui Chiew (Leizhou Min), with a preliminary description of its phonology, word classes and syntax. It examines variation among speakers and considers how the recorded patterns relate to regional variation and possible language contact.

**Fieldwork and documentation.** The research draws on wordlists, elicited sentences, narratives and conversation. My workflow connects field recordings with transcription, time-aligned annotation in ELAN and lexical data preparation. Praat supports acoustic analysis of tones and rhyme duration. These materials form the basis of the phonological and grammatical description.

**Comparative perspective.** I compare the recorded patterns with descriptions of Leizhou Min, Hainan Min and Malaysian Hokkien to assess regional variation and possible contact explanations. The project brings together language documentation, descriptive linguistics and comparative work on Southern Sinitic varieties.

*Research overview only. The thesis is still in preparation; the full text, recordings, lexicon and annotated corpus are not publicly available.*

## Publications

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
