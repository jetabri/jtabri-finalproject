---
layout: index
title: Home
title_key: navigation.home
stories_heading: "The History of the Psalmodia Cristiana"
objects_heading: "Object Collection"
---

{% assign lang = site.data.languages[site.telar_language] | default: site.data.languages.en %}
<!--
  EN: Default welcome content for this page comes from your language
  pack (lang.index_page.welcome in _data/languages/<telar_language>.yml).
  To replace it with your own, delete the line that follows and write
  your welcome content here in markdown.

  ES: El contenido de bienvenida predeterminado de esta página viene
  del paquete de idioma (lang.index_page.welcome en _data/languages/<telar_language>.yml).
  Para reemplazarlo con el tuyo, borra la línea que sigue y escribe
  tu contenido de bienvenida aquí en markdown.
-->

{{ lang.index_page.welcome | default: site.data.languages.en.index_page.welcome | markdownify }}

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4KV999Zn5F6Glv6RaZ6pEpIa9pSs2cchwjaiyCuOFrA&s)
The Psalmodia Cristiana (1583) is a monumental work by Franciscan friar Bernardino de Sahagún which contains 333 psalms written entirely in the Nahuatl language of then-New Spain's indigenous populations. On this site, you can explore the context, history, and lasting legacy of the Psalmodia.