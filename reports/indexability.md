# Indexability Audit

- Site: `https://consultants.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 6 |
| WORTHY | 2 |
| FIX-FIRST | 3 |
| NOT-INDEXABLE | 1 |
| Hard failures | 1 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/blog/` | 68 | NOT-INDEXABLE | canonical, sitemap, word_count, title, meta_description, structured_data |
| `/konsultan/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/kontak-kami/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/layanan/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/tentang-kami/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
