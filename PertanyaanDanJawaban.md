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

 
