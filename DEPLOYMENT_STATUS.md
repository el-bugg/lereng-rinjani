# Lereng Rinjani

Status: siap deploy melalui Render Blueprint (`render.yaml`).

- Web + API: `render.yaml` membuat web service Node dan database PostgreSQL secara otomatis. Login Render pemilik akun tetap diperlukan untuk membuat Blueprint.
- Health check: `/api/health`.
- Storefront mengambil harga, nama, dan stok langsung dari `/api/products`; stok `null` berarti dikonfirmasi admin, stok `0` menonaktifkan tombol tambah.
- Catatan: database PostgreSQL gratis Render berumur terbatas (30 hari per instance). Setelah kedaluwarsa, perlu dibuat database baru dan `DATABASE_URL` diperbarui.
