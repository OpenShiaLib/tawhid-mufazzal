# Source QA — tawhid-mufazzal (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 155 |
| blocks | 1457 |
| source → extracted chars | 251,068 → 251,611 (0.0% lost) |
| print page markers | 247 |
| footnote refs / bodies | 78 / 79 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: اشكال ديگر
- 3 paragraph(s) shorter than 12 chars — check for fragments
- 16 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست ها; فهرست اهم كتب و مقالاتى كه براى نوشتن حواشى اين كتاب و مقدمه از آنها استفاده شده و نام آنها ذيل حواشى آمده است.; فهرست کتاب
- 1 orphan footnote body(ies) (first: ch-049: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
