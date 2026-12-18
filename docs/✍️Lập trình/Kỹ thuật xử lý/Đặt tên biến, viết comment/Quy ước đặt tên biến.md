---
share: true
created: 2023-10-24T18:26
updated: 2026-11-10T23:03
---
![Progamming naming conventions for identifiers: camelCase, UpperCamelCase, kebab-case, snake_case, SCREAMING_SNAKE_CASE](https://images.prismic.io/sketchplanations/z565scjdEHZmBXsx_SP1002-CompoundNamingConventions.png?auto=format%2Ccompress&fit=max&w=3840)
## Kiểu viết
| Kiểu viết  | Ý nghĩa                                       | Ví dụ                   |
| ---------- | --------------------------------------------- | ----------------------- |
| ALL_CAP    | Hằng                                          | `SỐ_PI`                    |
| snake_case | Tên file. Riêng với Python thì là cả tên biến | `tên_file.js`           |
| kebab-case | URL                                           | `https://đường-dẫn-url` |
| camelCase  | Biến, hàm, phương thức                        | `vậtThể`                |
| PascalCase | Lớp, kiểu, giao diện                          | `VậtThể`                |

## Tiền tố
| Tiền tố       | Ý nghĩa                    | Ví dụ              |
| ------------- | -------------------------- | ------------------ |
| động từ       | Hàm                        | `runFunction()`    |
| động từ to be | Biến boolean               | `isTrue`           |
| `_`           | Biến riêng (private/local) | `_privateMethod()` |
| `$`           | Dùng trong jQuery          | `$_`               |
| `I`           | Interface                  | `IString`          |
| `T`           | Type                       | `TData`            |

Trong trường hợp `I` và `T` thì chúng được gọi là ký hiệu Hungary (Hungarian notation). Ngày xưa thì nó hữu ích, nhưng với những IDE mới hơn thì nó không còn cần thiết nữa. Dù vậy vẫn nên biết để có thể đọc code của người khác. 

Tuy nhiên có hai loại ký hiệu Hungary. Loại ở trên gọi là Hungary hệ thống, là thứ không còn được khuyến khích. Còn với loại Hungary app thì vẫn hữu ích. Để phân biệt được chúng và hiểu được tại sao có thể xem bài [Making Wrong Code Look Wrong – Joel on Software](https://www.joelonsoftware.com/2005/05/11/making-wrong-code-look-wrong/)

 [Snake Case VS Camel Case VS Pascal Case VS Kebab Case – What's the Difference Between Casings?](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/)
[Viblo](../../%CE%9E%20Ngu%E1%BB%93n%20v%C3%A0%20t%C3%A0i%20nguy%C3%AAn%20h%E1%BB%97%20tr%E1%BB%A3/%CE%9E%20Ngu%E1%BB%93n/Viblo.md), [Bàn về quy cách đặt tên (Naming Convention)](https://viblo.asia/p/ban-ve-quy-cach-dat-ten-naming-convention-3P0lPyem5ox)

[Việc đặt tên không có tiền tố gì sẽ tiện khi nó thường được dùng thường xuyên ở những nơi khác, ở trong một danh sách, hoặc khi dùng để liệt kê các thuộc tính](./Vi%E1%BB%87c%20%C4%91%E1%BA%B7t%20t%C3%AAn%20kh%C3%B4ng%20c%C3%B3%20ti%E1%BB%81n%20t%E1%BB%91%20g%C3%AC%20s%E1%BA%BD%20ti%E1%BB%87n%20khi%20n%C3%B3%20th%C6%B0%E1%BB%9Dng%20%C4%91%C6%B0%E1%BB%A3c%20d%C3%B9ng%20th%C6%B0%E1%BB%9Dng%20xuy%C3%AAn%20%E1%BB%9F%20nh%E1%BB%AFng%20n%C6%A1i%20kh%C3%A1c,%20%E1%BB%9F%20trong%20m%E1%BB%99t%20danh%20s%C3%A1ch,%20ho%E1%BA%B7c%20khi%20d%C3%B9ng%20%C4%91%E1%BB%83%20li%E1%BB%87t%20k%C3%AA%20c%C3%A1c%20thu%E1%BB%99c%20t%C3%ADnh.md)
