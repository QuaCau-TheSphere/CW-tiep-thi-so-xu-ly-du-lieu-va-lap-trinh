---
share: true
created: 2023-10-30T14:29
updated: 2026-12-12T22:27
---
![](https://i.sstatic.net/GhE7a.png)
Nếu muốn so sánh với cache thì dùng --cache. 
## So sánh cùng một tệp giữa hai commit
```bash
git diff <commit 1> <commit 2> -- <file>
```
## So sánh hai tệp khác nhau giữa hai commit
```bash
git diff <commit 1>:<file 1> <commit 2>:<file 2>
```

<iframe width="560" height="315" src="https://www.youtube.com/embed/watch?v=F1van9nShjA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
![git diff Can Be Used Outside of a Git Repo and It Has Useful Features - YouTube](https://www.youtube.com/watch?v=-0rq24zVn2Q)