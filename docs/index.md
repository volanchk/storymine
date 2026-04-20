---
layout: home
title: "Storymine devlog"
---

Hello. This is a Storymine developer's blog. 
Storymine is a small project inspired by D&D game engine (imagination)
and classic roguelike ASCII games. 
Let's see where this takes us. 

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url }})
*{{ post.date | date: "%d.%m.%Y" }}*

{{ post.excerpt }}
{% endfor %}
