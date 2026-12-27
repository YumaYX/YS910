---
layout: default
---

本プロジェクトは、Red Hat Enterprise Linuxクローンを使用した検証の記録である。
よく使うコマンドや設定集を紹介する。

{% for category in  site.categories %}
## {{ forloop.index }} {{ category[0] }}
{% for post in site.posts reversed %}{% if post.category == category[0] %}1. [{{ index }} {{ post.title }}]({{ site.baseurl }}{{ post.url }})
{% endif %}{% endfor %}{% endfor %}

## その他

- [コマンド集](https://yumayx.github.io/docs/)
- [プロジェクトレポジトリ](https://github.com/YumaYX/YS910)
- [高可用性冗長構成 - 検証記録(theshow)](https://yumayx.github.io/theshow/)
