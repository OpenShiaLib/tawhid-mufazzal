# Source QA — tawhid-mufazzal (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 132 |
| blocks | 2027 |
| source → extracted chars | 251,669 → 251,670 (-0.0% lost) |
| print page markers | 247 |
| footnote refs / bodies | 78 / 78 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x7: اشاره
- duplicate chapter title x2: اشكال ديگر
- 200 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست اهم كتب و مقالاتى كه براى نوشتن حواشى اين كتاب و مقدمه از آنها استفاده شده و نام آنها ذيل حواشى آمده است.; فهرست کتاب

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
