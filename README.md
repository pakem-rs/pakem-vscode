# 🚀 Pakem Framework Tools (VS Code & Cursor Extension)

> **"Look like Laravel, Run at Rust Speed."**  
> Ekstensi resmi untuk ekosistem **Pakem Framework**, **Pakem Blade Engine (`.blade.rs`)**, dan **Indonesian Script (`.is`)**.

---

## ✨ Fitur-Fitur Utama

### 🎨 1. Syntax Highlighting Lengkap
- **Pakem Blade (`.blade.rs`, `.blade.php`)**:
  - Pewarisan template: `@extends`, `@section`, `@yield`, `@stack`, `@push`.
  - Kontrol alur: `@if`, `@foreach`, `@forelse`, `@empty`, `@switch`, `@case`.
  - Komponen Blade: `<x-alert ... />`, `<x-card>...</x-card>`, dan `<x-slot:header>`.
  - Proteksi & Minifikasi: `@productionShield`, `@vite`, `@csrf`, `@method`.
  - Ekspresi Blade: `{{ $var }}`, `{!! $raw !!}`, `{{-- comment --}}`, dan filter pipeline `{{ $total | rupiah }}`.
- **Indonesian Script (`.is`)**:
  - Kata kunci bahasa Indonesia: `fungsi`, `jika`, `selain_itu`, `kembalikan`, `variabel`, `benar`, `salah`.

---

### ⚡ 2. Kumpulan Snippet Cerdas (IntelliSense Snippets)

#### A. Blade Snippets (`.blade.rs`):
| Prefix | Deskripsi |
| :--- | :--- |
| `b:extends` | Template pewarisan layout `@extends` + `@section` |
| `b:component` | Blok komponen Blade `<x-...>...</x-...>` |
| `b:component:self` | Komponen *self-closing* `<x-alert ... />` |
| `b:slot` | Named slot `<x-slot:header>` |
| `b:include` | Sub-view `@include` dengan array parameter |
| `b:include:compact` | Sub-view `@include` dengan `compact(...)` |
| `b:shield` | Direktif `@productionShield` (Anti-Inspect & Anti-DevTools) |
| `b:vite` | Asset bundler `@vite(['...'])` |
| `b:csrf` | Direktif keamanan form `@csrf` |
| `b:foreach` | Perulangan `@foreach` |
| `b:forelse` | Perulangan dengan fallback `@forelse ... @empty` |
| `b:auth` | Blok pengecekan login `@auth ... @guest` |
| `b:wasm` | Pemanggilan plugin WebAssembly `@wasm('plugin', 'func', $arg)` |
| `b:eval_is` | Evaluasi skrip Indonesian Script `@eval_is('skrip.is', 'func', $arg)` |

#### B. Rust Backend Snippets (`.rs`):
| Prefix | Deskripsi |
| :--- | :--- |
| `p:controller:view` | Controller Web View dengan Unified `Request` bundle & `View::make` |
| `p:controller:api` | Controller REST API dengan `PakemResult` & Paginasi otomatis |
| `p:model` | Struct Model ORM `#[derive(PakemModel)]` |
| `p:relation:has_many` | Makro relasi deklaratif `has_many!(...)` |
| `p:relation:belongs_to` | Makro relasi deklaratif `belongs_to!(...)` |
| `p:relation:belongs_to_many` | Makro relasi deklaratif `belongs_to_many!(...)` |
| `p:routes:web` | Modul routing web `Router::new().route(...)` |

---

## 🛠️ Pemasangan

Ekstensi ini dapat dipasang langsung pada:
1. **Visual Studio Code**
2. **Cursor AI IDE**
3. **Windsurf / VSCodium**

---

## 📄 Lisensi

Dilisensikan di bawah [MIT License](LICENSE).
