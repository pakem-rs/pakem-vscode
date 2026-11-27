# 📝 Changelog — `pakem-vscode`

Semua perubahan penting pada ekstensi **Pakem Framework Tools for VS Code / Cursor** didokumentasikan di dalam berkas ini.

Format pencatatan mengacu pada [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) dan mengikuti standar [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.0] - 2026-11-27

### 🎉 Initial Release
- **Syntax Highlighting**:
  - Dukungan penyorotan sintaksis TextMate Grammar penuh untuk template Pakem Blade (`.blade.rs`, `.blade.php`).
  - Penyorotan kata kunci deklaratif `@extends`, `@section`, `@productionShield`, `<x-... />`, `@vite`, dan filter pipa `|`.
  - Penyorotan bahasa skrip Indonesia (`.is`).
- **Snippets Suite**:
  - Kumpulan snippets Blade (`b:extends`, `b:component`, `b:slot`, `b:include`, `b:shield`, `b:foreach`, `b:auth`, dll.).
  - Kumpulan snippets Rust Pakem (`p:controller:view`, `p:controller:api`, `p:model`, `p:relation:*`, `p:routes:web`).
  - Kumpulan snippets Indonesian Script (`is:fungsi`, `is:jika`).
- **Language Configuration**:
  - Konfigurasi auto-closing brackets dan komentar block Blade `{{-- --}}`.
