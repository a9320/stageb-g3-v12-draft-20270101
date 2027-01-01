# CHUNKS_MANIFEST · givegpt.rar · base64 分块（12 块）

**目标文件**：`givegpt.rar`，66078 字节，SHA-256 `2cf2e237a294110a353984ab26560ffc822798ef1c5336fbc6dbc2dc30adf16c`。
**拼法**：按 part01 → part12 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 88104 个字符的 base64 串；`base64.b64decode(...)` 后应为 66078 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `318754745ae046fcd8b3e8fcc67fa7d6385b46b2fa68eb2d7a7153618abfb4c8` | 6000 | `b2b1226a40dcd38af69d24c7db1d2864041c36b9eb35649c1b37e8000b852516` |
| `part02.txt` | 8000 | `e0adffe9ddc97ed2d5824b5e810115cfecea241c397d55ec3eeb2ada743186cb` | 6000 | `1d961efd86cfe302c8187ecbbc7f800982d3855ab76cbba89995de587e11720a` |
| `part03.txt` | 8000 | `c6313bee8a0ed5cfc65e03da091faef2b25d79f16b053351ef83887023e244da` | 6000 | `b17ef77888e840a00d45abd79d62f764df312fe47b11a6b01ba49adaa3a2c2c1` |
| `part04.txt` | 8000 | `a30eb0b2d8aa357a5fb5494cd16b80d3d61ea49d532755254405b17076cb29ee` | 6000 | `d94b2c9a1116fa992d1d377a7a29dcc257f78261bead54e0bad2d2b58a8cc0b7` |
| `part05.txt` | 8000 | `03d60cb94e347e6b3fb3c391f935da1b0a47a78893412909a848a64ba9dfdad2` | 6000 | `38a18924b23162c268f87fe69e1a57be086c97b23cef2bce2aeb8b6f0ba40c12` |
| `part06.txt` | 8000 | `47be5cdabfbf2a5d433e6b047bd8b916f2f9a34e7fe92e91aef1abcf5e672d30` | 6000 | `4bc1726189b96b5f1f8a35fa5a06d890a9f9f5966c384e1d0be4f85db690ece1` |
| `part07.txt` | 8000 | `5bc5dac864a27ef90134581d2affb0f82b58b6f345c5dd5bc485c2744ce5267e` | 6000 | `66e44b5992e59c6252b879e6bb8a29df3197f59453b82e234d7d5e7195c633cc` |
| `part08.txt` | 8000 | `74c273f6a5f932fc0300f5e31c9c63a362b83cd0e4464ee2d118455105612e26` | 6000 | `04da8b805b3520363774d2e25f4cb3f47a99116c7b21cc0c393449711523a12f` |
| `part09.txt` | 8000 | `0ea2a2d063220b477a86e4bf40b9c59dd8ee3262be871d4357eae3948e97f410` | 6000 | `40b3ad3823f40c37c3a3e6d907eab8fda23551aead0265bf50b3edf22aebb824` |
| `part10.txt` | 8000 | `a7427fd419e23831aa5f177dc60b6a8dcea6420ac8057d97386cdca689b9c048` | 6000 | `ecb404864fea075150efa13c1cb14102db03a92396c99ba920f58842e3340462` |
| `part11.txt` | 8000 | `224fe3f3218c3a70e9773864f1eac36a39a2e2e5b812298334eee398de5a3cfa` | 6000 | `d661f043035daf30e3a3968417021cd4c233194d13c57fe5675279178d517539` |
| `part12.txt` | 104 | `31ed1e34f9f14aafb9a41a29b602934249db37f3b6b81366518d9b913b81ec6e` | 78 | `b64d93e59217dd455e2093dd9fa3162c5492d9b983699e0f53cddadbba66b8d8` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "318754745ae046fcd8b3e8fcc67fa7d6385b46b2fa68eb2d7a7153618abfb4c8", "decoded_bytes": 6000, "decoded_sha256": "b2b1226a40dcd38af69d24c7db1d2864041c36b9eb35649c1b37e8000b852516"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "e0adffe9ddc97ed2d5824b5e810115cfecea241c397d55ec3eeb2ada743186cb", "decoded_bytes": 6000, "decoded_sha256": "1d961efd86cfe302c8187ecbbc7f800982d3855ab76cbba89995de587e11720a"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "c6313bee8a0ed5cfc65e03da091faef2b25d79f16b053351ef83887023e244da", "decoded_bytes": 6000, "decoded_sha256": "b17ef77888e840a00d45abd79d62f764df312fe47b11a6b01ba49adaa3a2c2c1"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "a30eb0b2d8aa357a5fb5494cd16b80d3d61ea49d532755254405b17076cb29ee", "decoded_bytes": 6000, "decoded_sha256": "d94b2c9a1116fa992d1d377a7a29dcc257f78261bead54e0bad2d2b58a8cc0b7"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "03d60cb94e347e6b3fb3c391f935da1b0a47a78893412909a848a64ba9dfdad2", "decoded_bytes": 6000, "decoded_sha256": "38a18924b23162c268f87fe69e1a57be086c97b23cef2bce2aeb8b6f0ba40c12"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "47be5cdabfbf2a5d433e6b047bd8b916f2f9a34e7fe92e91aef1abcf5e672d30", "decoded_bytes": 6000, "decoded_sha256": "4bc1726189b96b5f1f8a35fa5a06d890a9f9f5966c384e1d0be4f85db690ece1"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "5bc5dac864a27ef90134581d2affb0f82b58b6f345c5dd5bc485c2744ce5267e", "decoded_bytes": 6000, "decoded_sha256": "66e44b5992e59c6252b879e6bb8a29df3197f59453b82e234d7d5e7195c633cc"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "74c273f6a5f932fc0300f5e31c9c63a362b83cd0e4464ee2d118455105612e26", "decoded_bytes": 6000, "decoded_sha256": "04da8b805b3520363774d2e25f4cb3f47a99116c7b21cc0c393449711523a12f"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "0ea2a2d063220b477a86e4bf40b9c59dd8ee3262be871d4357eae3948e97f410", "decoded_bytes": 6000, "decoded_sha256": "40b3ad3823f40c37c3a3e6d907eab8fda23551aead0265bf50b3edf22aebb824"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "a7427fd419e23831aa5f177dc60b6a8dcea6420ac8057d97386cdca689b9c048", "decoded_bytes": 6000, "decoded_sha256": "ecb404864fea075150efa13c1cb14102db03a92396c99ba920f58842e3340462"}, {"part": "part11.txt", "chars": 8000, "text_sha256": "224fe3f3218c3a70e9773864f1eac36a39a2e2e5b812298334eee398de5a3cfa", "decoded_bytes": 6000, "decoded_sha256": "d661f043035daf30e3a3968417021cd4c233194d13c57fe5675279178d517539"}, {"part": "part12.txt", "chars": 104, "text_sha256": "31ed1e34f9f14aafb9a41a29b602934249db37f3b6b81366518d9b913b81ec6e", "decoded_bytes": 78, "decoded_sha256": "b64d93e59217dd455e2093dd9fa3162c5492d9b983699e0f53cddadbba66b8d8"}]
```

