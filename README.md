# Development GitHub Pages

Repositori ini digunakan sebagai lingkungan pengembangan pribadi untuk GitHub Pages.

**URL GitHub Pages:** https://itsfahreza.github.io/dev/

## Struktur Branch

| Branch | Fungsi |
|---|---|
| `main` | Branch utama. Hanya berisi README dan konfigurasi default GitHub Pages. |
| `dep-<unix_timestamp>` | Branch terpisah untuk development dan deployment. |

## Alur Deployment

Deployment menggunakan pendekatan **branch-based deployment**. Setiap versi dikembangkan pada branch tersendiri, sedangkan branch yang dipublikasikan ditentukan melalui konfigurasi GitHub Pages.

### Diagram Alur

```mermaid
flowchart TB
    MAIN["Branch main"]
    CREATE["Branch dep-&lt;unix_timestamp&gt;"]
    DEV["Perubahan & Update<br/> Code"]
    PUSH["Commit & Push<br/>(GitHub Repository)"]
    CONFIG["Pilih Branch Deployment<br/>(GitHub Pages)"]
    DEPLOY["Proses Deployment<br/>(GitHub Pages)"]
    LIVE["Website Live"]

    MAIN -->|"Buat branch dari main"| CREATE
    CREATE --> DEV
    DEV --> PUSH
    PUSH --> CONFIG
    CONFIG --> DEPLOY
    DEPLOY --> LIVE

    classDef default fill:#f6f8fa,stroke:#d1d9e0,color:#1f2328
    classDef primary fill:#eaeef2,stroke:#afb8c1,color:#1f2328
    classDef success fill:#dafbe1,stroke:#1f883d,color:#1f2328

    class MAIN primary
    class LIVE success
```

### Tahapan Deployment

**1. Membuat branch deployment**

Branch baru selalu dibuat dari `main` dengan nama berdasarkan Unix timestamp.

```bash
git switch main
git switch -c dep-$(date +%s)
```

**2. Melakukan development web**

Seluruh perubahan dilakukan pada branch deployment yang baru dibuat.

```bash
git add .
git commit -m "Update deployment"
git push -u origin HEAD
```

**3. Memilih branch untuk deployment**

Buka pengaturan:

`Repository → Settings → Pages`

Pada bagian **Build and deployment**, pilih:

- Source: `Deploy from a branch`
- Branch: `dep-<unix_timestamp>`
- Folder: `/ (root)`

Kemudian simpan konfigurasi.

**4. Website dipublikasikan**

GitHub Pages akan mengambil konten dari branch yang dipilih dan memublikasikannya ke URL GitHub Pages.

### Alur Deployment Berikutnya

Untuk setiap pembaruan, proses yang sama diulangi dengan membuat branch deployment baru.

```mermaid
flowchart TB
    MAIN["main"]

    D1["dep-1730000000"]
    D2["dep-1730001000"]
    D3["dep-1730002000"]

    SELECT["Branch yang dipilih<br/>(GitHub Pages Settings)"]
    LIVE["Website Live"]

    MAIN --> D1
    MAIN --> D2
    MAIN --> D3

    D1 -.-> SELECT
    D2 -.-> SELECT
    D3 -.-> SELECT

    SELECT --> LIVE

    classDef default fill:#f6f8fa,stroke:#d1d9e0,color:#1f2328
    classDef primary fill:#eaeef2,stroke:#afb8c1,color:#1f2328
    classDef success fill:#dafbe1,stroke:#1f883d,color:#1f2328

    class MAIN primary
    class LIVE success
```

Setiap branch deployment berdiri sendiri dan dapat dipilih sebagai sumber publikasi. Hanya satu branch yang dipilih sebagai sumber GitHub Pages pada satu waktu.

## Ketentuan Repository

- `main` adalah branch utama dan tidak digunakan untuk deployment.
- `main` hanya berisi README dan konfigurasi default GitHub Pages.
- Setiap deployment menggunakan branch baru dengan format `dep-<unix_timestamp>`.
- Branch deployment tidak pernah di-pull atau di-merge kembali ke `main`.
- Pemilihan versi website dilakukan melalui pengaturan publishing source GitHub Pages.

---

*Setiap deployment dikelola secara independen melalui branch tersendiri, sementara `main` tetap menjadi branch utama untuk konfigurasi dasar.*