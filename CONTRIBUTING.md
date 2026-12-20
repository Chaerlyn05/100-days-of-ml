# Contributing

Terima kasih sudah mampir! Repo ini bagian dari perjalanan *learning in public* — saran, koreksi konsep, atau perbaikan typo sangat diterima.

## Workflow
1. Fork repo ini dan buat branch baru dari `main`.
2. Lakukan perubahan kecil yang fokus pada satu topik.
3. Commit menggunakan format **Conventional Commits**.
4. Buka Pull Request dengan deskripsi singkat perubahanmu.

## Conventional Commits
Format dasar:
```text
<type>(<scope>): <ringkasan singkat>
```

Tipe yang umum dipakai:
- `feat`: fitur, halaman, catatan, atau eksperimen baru
- `fix`: perbaikan bug atau kesalahan konsep
- `docs`: perubahan README, catatan belajar, atau dokumentasi
- `style`: perapian format, CSS, atau whitespace
- `refactor`: merapikan struktur tanpa mengubah perilaku
- `chore`: konfigurasi, `.gitignore`, atau pemeliharaan ringan
- `ci`: perubahan GitHub Actions / workflow

Contoh:
```text
feat(python): add list comprehension practice notes
docs: update learning roadmap checklist
fix(ui): adjust hero spacing on mobile view
```

## Keamanan
Jangan pernah meng-commit `.env`, API key, token, atau data pribadi sensitif.
