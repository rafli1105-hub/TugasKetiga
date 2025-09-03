# TugasKetiga
# Abstract class 
Adalah kelas yang didefinisikan dengan kata kunci abstract dan tidak dapat dibuat objek secara langsung. Kelas ini bisa berisi method biasa maupun method abstrak, yaitu method tanpa isi yang harus diimplementasikan oleh kelas turunannya. Abstract class berfungsi sebagai kerangka dasar bagi kelas turunan, memaksa turunan untuk mengimplementasikan method abstrak, dan mendukung polymorphism karena objek turunan dapat diperlakukan sebagai objek abstract class.

# Overloading
Adalah teknik di mana sebuah kelas memiliki beberapa method dengan nama yang sama, tetapi berbeda dalam parameter, baik jumlah, tipe, atau urutannya. Return type bisa sama atau berbeda, namun itu tidak memengaruhi overloading. Overloading memberikan fleksibilitas dalam pemanggilan method dengan variasi input yang berbeda, sehingga kode menjadi lebih ringkas dan konsisten.

# Overriding
terjadi ketika sebuah subclass menulis ulang method yang ada di superclass dengan nama, parameter, dan return type yang sama. Biasanya menggunakan anotasi @Override untuk memperjelas bahwa method tersebut meng-override. Overriding memungkinkan subclass memberikan perilaku yang lebih spesifik, mendukung runtime polymorphism, dan memungkinkan pengembangan kode lebih fleksibel tanpa mengubah kode superclass.

# STEPS
Abstract
1. Membuat 3 Interface : Terbang, Berjalan, Makan
2. Membuat 3 class abstract : Hewan, Burung Purba, dan Burung Modern
4. Membuat class extends : Kasuari extends burungpurba
5. Membuat class implements : bebek extends burungmodern implements dari 3 interface tadi

# Overload & Override
1. Membuat class induk : hewan
2. Membuat overload
3. Membuat class turunan : burung
4. Membuat override dari kelas atas
