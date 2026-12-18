---
share: true
updated: 2026-12-13T17:42
created: 2026-12-13T17:41
---
Khái niệm:: 
```
# normalize line endings
*       text=auto
*.sh    text eol=lf
*.bat   text eol=crlf

# never convert, diff or text-merge these
*.png   binary

# don't show content diffs
*.lock  -diff

# on merge conflicts, use a custom driver (here: keep our version)
config.yml  merge=ours

# run a filter on add/checkout (this is how Git LFS works)
*.psd   filter=lfs diff=lfs merge=lfs -text

# leave out of `git archive`
tests/  export-ignore
```
Nguồn:: 
