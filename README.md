Experimen 1
Di bagian komentar ada nama hacker
Experimen 2
Muncul pop up XSS via img!
Karena JavaScript tidak hanya bisa dijalankan melalui tag <script>, tetapi juga melalui atribut event pada elemen HTML seperti onerror. Pada tag <img>, ketika gambar gagal dimuat, browser otomatis menjalankan kode JavaScript yang ada di atribut onerror, sehingga XSS tetap terjadi meskipun tidak menggunakan tag <script>.
Experimen 3
Cookie yang muncul di alert
Cookie: visitCount=224; sessionId=abc123xyz; username=JohnDoe
Jika diganti maka Browser korban otomatis mengirim request ke server attacker, Cookie korban ikut terkirim.Attacker bisa mencuri session login
Experimen 4 
Background berubah jadi merah
Experimen 5
Semua komentar hanya menjadi teks, dan tidak ada perubahan di dalam layout yaitu background menjadi warna merah
Experimen 6
Versi secure tidak rentan terhadap XSS karena input dari user tidak diperlakukan sebagai kode HTML atau JavaScript, melainkan sebagai teks biasa.
Pada versi vulnerable, innerHTML membuat browser menafsirkan isi userInput sebagai HTML. Jika di dalamnya ada tag atau event JavaScript, browser akan memproses dan mengeksekusinya, sehingga XSS bisa terjadi.
Sebaliknya, pada versi secure, textContent memastikan semua input user ditampilkan apa adanya sebagai teks. Tag seperti <script> atau <img onerror=...> tidak dijalankan, hanya ditampilkan sebagai tulisan, sehingga JavaScript berbahaya tidak pernah dieksekusi dan XSS tidak bisa terjadi.

Pertanyaan Refleksi
1. Mengapa <img onerror> bisa menjalankan JavaScript?

Karena atribut event pada elemen HTML seperti onerror memang dirancang untuk mengeksekusi JavaScript ketika suatu kejadian terjadi. Saat gambar gagal dimuat, browser otomatis menjalankan kode JavaScript yang ada di atribut onerror, sehingga JavaScript tetap bisa dijalankan meskipun tidak menggunakan tag <script>.

2. Apa perbedaan antara Stored XSS dan Reflected XSS dari perspektif attacker?

Pada Stored XSS, payload berbahaya disimpan di server atau database sehingga akan dijalankan setiap kali halaman dibuka oleh korban, tanpa perlu interaksi tambahan dari attacker. Pada Reflected XSS, payload tidak disimpan dan hanya dijalankan jika korban mengklik link atau mengirim request tertentu yang berisi payload tersebut.

3. Mengapa HttpOnly cookie penting dalam konteks XSS?

Karena cookie dengan atribut HttpOnly tidak dapat diakses melalui JavaScript. Walaupun attacker berhasil melakukan XSS, mereka tidak bisa membaca atau mencuri cookie session menggunakan document.cookie, sehingga risiko pengambilalihan akun dapat dikurangi.

4. Jika kamu perlu menampilkan rich text (dengan formatting), bagaimana caranya agar tetap aman?

Dengan melakukan sanitasi HTML, yaitu hanya mengizinkan tag tertentu yang aman seperti <b>, <i>, atau <p>, dan menghapus semua script serta event berbahaya. Cara ini memungkinkan formatting tetap tampil tanpa memberi celah eksekusi JavaScript.

5. Apa kegunaan Content Security Policy (CSP) header?

Content Security Policy digunakan untuk membatasi sumber konten yang boleh dijalankan oleh browser, seperti JavaScript, gambar, atau iframe. Dengan CSP, browser dapat memblokir script berbahaya walaupun XSS berhasil disisipkan, sehingga menjadi lapisan perlindungan tambahan terhadap serangan XSS.
