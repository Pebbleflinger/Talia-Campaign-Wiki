---
type: article
aliases:
  - Loki
tags:
  - Jotunheim
---
The cunning king of the Frost Giants. He rules over his realm of [[Jotunheim]].

---

> [!NOTE]- Mentioned in Sessions
> 
> ```base
> filters:
>   and:
>     - type == "session"
>     - file.hasLink(this.file)
> views:
>   - type: list
>     name: List
>     sort:
>       - property: file.name
>         direction: DESC
> ```

