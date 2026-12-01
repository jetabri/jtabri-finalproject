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

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4KV999Zn5F6Glv6RaZ6pEpIa9pSs2cchwjaiyCuOFrA&s) ![](https://thumb.wikimedia.org/wikipedia/commons/thumb/b/bb/Bernardino_de_Sahag%C3%BAn.jpg/250px-Bernardino_de_Sahag%C3%BAn.jpg?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)

This Telar website allows visitors to retrace the history of Bernardino de Sahagún's Psalmodia Cristiana, a collection of 333 psalms adapted to the Nahua language and performance style. Using the "Stories" feature, you can explore the intricate details of the Psalmodia, the sociohistorical context in which it was created, and its critical reception, both at the time and in current scholarly discourse. Ultimately, viewers will discover that, through its unique blend of Catholic faith and Nahua culture, the Psalmodia Cristiana represents a unique evangelization project that was simultaneously colonialist and uniquely sensitive to the indigenous heritage of the Nahua people.