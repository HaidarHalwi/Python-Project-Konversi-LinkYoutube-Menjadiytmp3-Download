"# Python-Project-Konversi-LinkYoutube-MenjadiYtMp3-Download" 

🎧 YouTube to MP3 Downloader for Jupyter Notebooks
Deskripsi Proyek
Proyek ini menyediakan widget interaktif berbasis Python yang memungkinkan pengguna mendownload video YouTube dan mengkonversinya langsung menjadi file audio MP3 berkualitas tinggi (192kbps) dari lingkungan Jupyter Notebook atau Jupyter Lab. Proyek ini sangat ideal untuk pengguna yang bekerja dalam lingkungan data science atau pengembangan Python dan ingin mengelola aset audio tanpa harus meninggalkan notebook mereka.

Fitur Utama
- Antarmuka Widget Interaktif: Menggunakan ipywidgets untuk menyediakan input box (hingga 3 link) dan tombol Download MP3 yang mudah digunakan.
- Kualitas Audio Terbaik: Mendownload best audio stream yang tersedia dari YouTube.
- Konversi MP3 Otomatis: Menggunakan yt-dlp dan FFmpeg untuk secara otomatis mengekstrak audio dan mengkonversinya ke format MP3 (192kbps).
- Pelaporan Status Real-time: Menampilkan progress download (persentase) dan status konversi secara real-time di bawah tombol.

Persyaratan (Dependencies)
Proyek ini membutuhkan dua library Python dan satu program eksternal:

1. Python Libraries:
- yt-dlp (Untuk mendownload video dari YouTube).
- ipywidgets (Untuk antarmuka widget di Jupyter).

2. Program Eksternal Wajib:
- FFmpeg (Wajib untuk proses konversi dari format audio mentah ke MP3).

Cara Instalasi
Pastikan Anda menjalankan perintah ini di sel pertama Jupyter Notebook Anda:
# 1. Instalasi Library Python
!pip install yt-dlp ipywidgets

# 2. Pastikan FFmpeg Terinstal
# Jika Anda di Windows/Mac/Linux, instal FFmpeg secara global di sistem Anda.
# Jika Anda menggunakan Google Colab, jalankan:
# !sudo apt-get install ffmpeg

Catatan Penting Mengenai FFmpeg
Jika Anda mengalami error "ffprobe and ffmpeg not found" meskipun sudah menginstal FFmpeg secara global, berarti kernel Jupyter Anda tidak dapat menemukan lokasinya di variabel PATH.

Solusi: Anda harus secara eksplisit mengatur lokasi FFmpeg di kode Python, di dalam variabel ydl_opts dengan kunci 'ffmpeg_location'.

Contoh penyesuaian di kode:
# GANTI PATH INI dengan lokasi folder 'bin' tempat ffmpeg.exe berada di PC Anda
FFMPEG_BIN_PATH = 'C:\\path\\to\\ffmpeg\\bin' 

ydl_opts = {
    # ... konfigurasi lainnya ...
    'ffmpeg_location': FFMPEG_BIN_PATH, 
    # ...
}
