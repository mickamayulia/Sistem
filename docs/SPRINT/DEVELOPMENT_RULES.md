# Development Rules

- Jangan mengubah struktur database tanpa memperbarui PRD.
- Jangan membuat fitur yang tidak ada di PRD.
- Semua business logic harus berada di Service.
- Controller hanya menangani request dan response.
- Gunakan Eloquent ORM, jangan query SQL mentah kecuali benar-benar diperlukan.
- Setiap perubahan harus menjaga aplikasi tetap dapat dijalankan.
- Jika ada konflik dengan PRD, PRD menjadi acuan utama.