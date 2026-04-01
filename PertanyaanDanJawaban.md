JAWABAN PRAKTIKUM 1

 1. proses penukaran (swap) dua elemen yang bersebelahan pada Bubble Sort. Jika elemen di posisi j-1 lebih besar dari elemen di posisi j, maka kedua elemen ditukar posisinya menggunakan variabel temp sebagai penyimpanan sementara. Tujuannya agar elemen yang lebih kecil bergerak ke kiri dan elemen yang lebih besar bergerak ke kanan, sehingga array terurut secara ascending.

 2. int min = i;
for (int j = i+1; j < jumData; j++) {
    if (data[j] < data[min]) {
        min = j;
    }
}

 3. j >= 0 memastikan indeks tidak keluar batas kiri array (tidak minus)
data[j] > temp selama elemen sebelumnya masih lebih besar dari elemen yang sedang disisipkan (temp), terus geser ke kanan
Jika salah satu syarat tidak terpenuhi, perulangan berhenti dan elemen temp disisipkan di posisi yang tepat.

 4. menggeser elemen di posisi j satu langkah ke kanan (ke posisi j+1), untuk membuat "ruang kosong" bagi elemen temp yang akan disisipkan. Proses ini terus berulang selama elemen sebelumnya masih lebih besar dari temp, sehingga pada akhirnya temp bisa diletakkan di posisi yang benar.

 JAWABAN PRAKTIKUM 2

  1. 5.3.4 Pertanyaan
    A. setiap tahap bubble sort, elemen terbesar sudah "menggelembung" ke posisi paling akhir dan tidak perlu dibandingkan lagi. Kalau i sampai length-1, perulangan terakhir tidak akan menghasilkan pertukaran apapun karena hanya tersisa 1 elemen, jadi cukup berhenti di length-2 (alias length-1 eksklusif)
    B. Setiap kali perulangan i selesai satu putaran, satu elemen terbesar sudah berada di posisi akhir yang benar dan tidak perlu dibandingkan lagi. Jadi range perbandingan j dikurangi sebanyak i setiap tahapnya agar tidak memproses elemen yang sudah terurut.
    c. Perulangan i berlangsung 49 kali (dari i=0 sampai i=48, karena syaratnya i < 50-1). Jumlah tahap bubble sort yang ditempuh juga 49 tahap.

2. modifikasi DONE.