# Travel Destination Explorer

# Deskripsi Singkat
Travel Destination Explorer adalah aplikasi React berbasis TypeScript yang menampilkan daftar destinasi wisata populer. Pengguna dapat menandai tempat favorit mereka, dan daftar favorit akan diperbarui secara dinamis di layar.

# Komponen Utama
1.App.tsx 
   Komponen utama aplikasi yang merender halaman utama dan memanggil `TravelDestination`.

2.TravelDestination.tsx
   Komponen induk yang:
   - Menyimpan data destinasi dalam bentuk array.
   - Mengelola *state* daftar favorit menggunakan `useState`.
   - Mengirim data ke komponen anak melalui *props*.
   - Menampilkan perubahan tampilan secara dinamis ketika data favorit berubah.

3.DestinationCard.tsx  
   Komponen anak untuk menampilkan kartu destinasi wisata, termasuk:
   - Nama destinasi
   - Lokasi
   - Rating
   - Gambar destinasi
   - Tombol aksi (Tambah/Hapus dari Favorit)

# Penggunaan Props dan State
- "Props:"  
  Digunakan di `DestinationCard` untuk menerima data dari `TravelDestination` (`name`, `location`, `rating`, `imageUrl`).

- "State:" 
  Digunakan di `TravelDestination` untuk menyimpan dan memperbarui daftar `favorites` secara dinamis:
  ```tsx
  const [favorites, setFavorites] = useState<Destination[]>([]);
