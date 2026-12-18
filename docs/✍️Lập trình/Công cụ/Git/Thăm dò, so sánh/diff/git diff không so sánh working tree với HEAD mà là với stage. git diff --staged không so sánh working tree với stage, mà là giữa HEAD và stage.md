---
share: true
created: 2023-10-30T14:29
updated: 2026-12-12T23:26
---

![](https://i.sstatic.net/GhE7a.png)
Nguồn:: [How to compare the working tree with a commit?](https://stackoverflow.com/a/8452932/3416774)
[Nếu không ghi commit thứ 2 thì sẽ diff với working tree](./N%E1%BA%BFu%20kh%C3%B4ng%20ghi%20commit%20th%E1%BB%A9%202%20th%C3%AC%20s%E1%BA%BD%20diff%20v%E1%BB%9Bi%20working%20tree.md)

```
git diff            (1)
git diff --cached   (2)
git diff HEAD       (3)
git diff AUTO_MERGE (4)
```

1. Changes in the working tree not yet staged for the next commit.
2. Changes between the index and your last commit; what you would be committing if you run `git` `commit` without `-a` option.
3. Changes in the working tree since your last commit; what you would be committing if you run `git` `commit` `-a`