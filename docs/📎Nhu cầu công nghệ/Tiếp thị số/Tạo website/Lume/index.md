---
share: true
created: 2023-10-30T14:29
updated: 2026-11-10T23:01
title: Lume
---
- **DOM API:** a way to manipulate html content using the same api than browsers. It allows to use browser libraries (prism and highlight.js for example, are plugins that use the DOM api to transform the html code)
- **CMS:** I think there isn't any other static site generator with its own CMS. Maybe Astro, that was adquired by cloudflare and use them to buil emdash, but it's not exactly a static site generator but a Wordpress-like site builder.
- **Shared data:** my experience using other ssg is that the way to store the data is confusing and sometimes too restrictive. Eleventy, for example has a _data file but also globalData, directory data files, template data files... In Lume it's just the filesystem structure, a simpler and more flexible way.
- **Plugins:** they don't require to learn the internals of Lume, there isn't any special API for plugins. They are just the same stuff that you can have in your _config.ts file, but in a function that you can import and use it.

Nguồn:: [Discord](https://discord.com/channels/794537085641818124/794537086278828094/1569451399182295081)
<iframe width="560" height="315" src="https://www.youtube.com/embed/watch?v=5lj0kCmC7L8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
- [Dùng extra_head để thêm HTML chứ không chèn trực tiếp vào markdown](./D%C3%B9ng%20extra_head%20%C4%91%E1%BB%83%20th%C3%AAm%20HTML%20ch%E1%BB%A9%20kh%C3%B4ng%20ch%C3%A8n%20tr%E1%BB%B1c%20ti%E1%BA%BFp%20v%C3%A0o%20markdown.md)
- [Các template engine và processor sẽ mặc định tìm tệp trong thư mục _includes](./C%C3%A1c%20template%20engine%20v%C3%A0%20processor%20s%E1%BA%BD%20m%E1%BA%B7c%20%C4%91%E1%BB%8Bnh%20t%C3%ACm%20t%E1%BB%87p%20trong%20th%C6%B0%20m%E1%BB%A5c%20_includes.md)
- [Tất cả mọi thứ đều phải ở trong src. Tất cả các đường dẫn đều bắt đầu từ src](./T%E1%BA%A5t%20c%E1%BA%A3%20m%E1%BB%8Di%20th%E1%BB%A9%20%C4%91%E1%BB%81u%20ph%E1%BA%A3i%20%E1%BB%9F%20trong%20src.%20T%E1%BA%A5t%20c%E1%BA%A3%20c%C3%A1c%20%C4%91%C6%B0%E1%BB%9Dng%20d%E1%BA%ABn%20%C4%91%E1%BB%81u%20b%E1%BA%AFt%20%C4%91%E1%BA%A7u%20t%E1%BB%AB%20src.md)
- [Theme thực chất là plugin có remote](./Theme%20th%E1%BB%B1c%20ch%E1%BA%A5t%20l%C3%A0%20plugin%20c%C3%B3%20remote.md)
- [Tất cả các thư mục bắt đầu bằng _ hoặc . mặc định đều bị bỏ ra](./T%E1%BA%A5t%20c%E1%BA%A3%20c%C3%A1c%20th%C6%B0%20m%E1%BB%A5c%20b%E1%BA%AFt%20%C4%91%E1%BA%A7u%20b%E1%BA%B1ng%20_%20ho%E1%BA%B7c%20.%20m%E1%BA%B7c%20%C4%91%E1%BB%8Bnh%20%C4%91%E1%BB%81u%20b%E1%BB%8B%20b%E1%BB%8F%20ra.md)

