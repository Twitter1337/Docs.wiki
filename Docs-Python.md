# **DOCS 1337SYNDICATE**
![ReLIFE](https://i.ibb.co/DRjkTGS/ReLIFE.jpg)
## **Dokumentasi Python**
Didokumentasi oleh 1337Syndicate.
#
## **Pengenalan Python**

Python merupakan bahasa pemrograman tingkat tinggi yang diracik oleh Guido van Rossum. Python memiliki sintaks yang mudah dibaca manusia, memiliki banyak fungsi - fungsi matematis dan juga statistis yang cocok digunakan dalam bidang artificial intelligence, machine learning, deep learning dan lain sebagainya.

## **Memahami Aturan Penulisan Sintaks**

Aturan penulisan sintaks pada python terbagi menjadi beberapa sub bahasan; mulai dari struktur baris kode, statemen, komentar, penugasan, indentasi, dan lain sebagainya.

- **Penulisan Statement**

Statement adalah sebuah intruksi atau kalimat perintah yang akan dieksekusi oleh komputer. Penulisan satu statement tidak diakhiri dengan tanda titik - koma ( `;` ). Sedangkan, bila kita ingin menulis lebih dari satu statement dalam satu baris, maka kita harus memisahkannya dengan titik - koma ( `;` ).

- **Penulisan String**

String adalah teks atau kumpulan dari karakter. String dalam pemrograman biasanya ditulis dengan dibungkus menggunakan tanda petik satu ( `'...'` ) ataupun tanda petik dua ( `"..."` ).

- **Penulisan Case**

Sintaks python bersifat case sensitive, artinya teks dari `kodeini` dan `KodeIni` dibedakan.

- **Penulisan Blok**

Blok program adalah kumpulan dari beberapa statement yang digabungkan dalam satu blok. Penulisan blok program harus ditambahkan indentasi.

- **Penulisan Komentar**

Komentar merupakan baris kode yang tidak akan dieksekusi. Komentar digunakan untuk memberikan informasi tambahan dan untuk menonaktifkan kode.

Beberapa cara menulis komentar pada pemrograman python.

Menggunakan tanda pagar `#` untuk penulisan komentar satu baris .

Contohnya
```
# Komentar
```

Menggunakan tanda petik selain untuk mengapit teks (string), tanda petik juga dapat digunakan untuk membuat komentar.
```
'Komentar'
```

```
"Komentar"
```

Komentar lebih dari satu baris.

```
'''
Komentar
Komentar
Komentar
'''
```

```
"""
Komentar
Komentar
Komentar
"""
```

## **Memahami Variabel dan Tipe Data**

Variabel merupakan tempat menyimpan data, sedangkan tipe data adalah jenis data yang disimpan dalam variabel.

Cara mengisi nilai variabel ditentukan dengan jenis datanya, misalkan untuk tipe data teks (string) maka harus diapit dengan tanda petik ( `"..."` ). Sedangkan untuk angka (integer) dan boolean tidak perlu diapit dengan tanda petik.

- **Membuat Variabel dan Tipe Data**

Contohnya

```
kode = "React, Django, MongoDB"
lab = 1337
print(kode)
print(lab)
```

Larutan `kode` dan `lab` merupakan variabel dari tipe data string `"React, Django, MongoDB"` dan tipe data integer `1337`.

Python akan secara otomatis mengenali jenis data atau tipe data yang disimpan dalam sebuah variabel.

Untuk memeriksa tipe data pada suatu variabel, kita bisa menggunakan fungsi `type()`.

Contohnya
```
>>> kode = "React, Django, MongoDB"
>>> lab = 1337
>>> type(kode)
<class 'str'>
>>> type(lab)
```

## **Memahami Cara Mengambil Input Dan Menampilkan Output**

- **Mengambil Input**

Python sudah menyediakan fungsi `input()` untuk mengambil masukan dari keyboard. Contohnya `input("Mengambil Input ")`.

Contohnya

```
kode = input()
print(kode)
```
Contohnya

```
print("Laboratorium")
print("`React\n`Django\n`MongoDB")
kode = input("Kelas ")
print(kode)
```
Artinya, teks yang kita masukan dari keyboard akan disimpan ke dalam sebuah variabel `kode` sebagai tipe data.

- **Menampilkan Output**

Untuk menampilkan output, kita menggunakan fungsi `print()`. Contohnya `print("Menampilkan Output ")`.

Contohnya

```
print("React, Django, MongoDB")
```

```
kode = "React, Django, MongoDB"
print(kode)
```

```
kode = "React, Django,"
print(kode + " MongoDB")
```

```
kode = "React, Django,"
print(kode, "MongoDB")
```

```
kode = "Laboratorium"
print(kode + " React," + " Django," + " MongoDB.")
```

```
kode = "Laboratorium"
print(kode, "React,", "Django,", "MongoDB.")
```

## **Memahami Operator**

Operator merupakan simbol - simbol yang digunakan untuk melakukan operasi tertentu.

- **Operator Aritmatika**

Opeartor aritmatika termasuk dalam operator yang paling sering digunakan dalam pemrograman.

| Operator         | Simbol           |
| ---------------- | ---------------- |
| Penjumlahan      | +                |
| Pengurangan      | -                |
| Perkalian        | *                |
| Pembagian        | /                |
| Sisa Bagi        | %                |
| Pemangkatan      | **               |

Contohnya

```
x = 37
y = 11

# Operator Penjumlahan
print(x + y)

# Operator Pengurangan
print(x - y)

# Operator Perkalian
print(x * y)

# Operator Pembagian
print(x / y)

# Operator Sisa Bagi
print(x % y)

# Operator Pemangkatan
print(x ** y)
```

- **Operator Pembanding**

Operator ini digunakan untuk membandingkan dua buah nilai. Operator ini juga dikenal dengan operator relasi dan sering digunakan untuk membuat sebuah logika atau kondisi.

| Operator                      | Simbol           |
| ----------------              | ---------------- |
| Lebih Besar                   | >                |
| Lebih Kecil                   | <                |
| Sama Dengan                   | ==               |
| Tidak Sama Dengan             | !=               |
| Lebih Besar Sama Dengan       | >=               |
| Lebih Kecil Sama Dengan       | <=               |

Contohnya

```
x = 37
y = 11

# Operator Lebih Besar
print(x > y)

# Operator Lebih Kecil
print(x < y)

# Operator Sama Dengan
print(x == y)

# Operator Tidak Sama Dengan
print(x != y)

# Operator Lebih Besar Sama Dengan
print(x >= y)

# Operator Kecil Sama Dengan
print(x <= y)
```

- **Operator Logika**

Operator logika digunakan untuk membuat operasi logika, seperti logika AND, OR, dan NOT.

| Operator                      | Simbol           |
| ----------------              | ---------------- |
| Logika AND                    | and              |
| Logika OR                     | or               |
| Negasi/Kebalikan              | not              |

Contohnya

```
x = 11

# Operator Logika AND
print(x > 3 and x < 37)

# Operator Logika OR
print(x > 3 or x < 37)

# Operator Negasi/Kebalikan
print(not(x > 3 and x < 37))
```

## **Memahami Percabangan**

Percabangan merupakan gambaran dari alur program yang bercabang, berlogika `jika...maka...` dan istilah ini juga bisa disebut dengan struktur kondisi. Percabangan dapat membuat suatu program berpikir untuk melakukan suatu tindakan sesuai dengan kondisi yang diberikan.

- **Struktur Percabangan If**

Percabangan if digunakan saat terdapat satu pernyataan. Kondisi if merupakan percabangan yang digunakan untuk menentukan tindakan apa yang dilakukan sesuai dengan kondisi tertentu. Kondisi if menyatakan tindakan untuk kondisi True.

Contohnya
```
kode = "React"

if (kode == "React"):
	print("Pustaka JavaScript untuk membangun antarmuka pengguna.")
```

Jika `kode == "React"` kondisi yang dinyatakan sesuai/True maka cetak teks `"Pustaka JavaScript untuk membangun antarmuka pengguna."`.

Kita menggunakan relasi sama dengan **( `==` )** untuk membandingkan isi variabel `kode`. Sedangkan tanda titik dua **( `:` )** adalah tanda untuk memulai blok kode.

- **Struktur Percabangan If/Else**

Percabangan if/else digunakan saat terdapat dua pernyataan kondisi. Kondisi if/else merupakan percabangan yang tidak hanya digunakan untuk menentukan tindakan berdasarkan suatu kondisi tertentu, tetapi juga menentukan tindakan jika kondisi yang dinyatakan tidak sesuai.

Contohnya

```
kode = "React"

if (kode == "Django"):
	print("Kerangka kerja web untuk perfeksionis dengan tenggat waktu.")

else:
    print("Kelas tidak ditemukan.")
```

Jika `kode == "Django"` kondisi yang dinyatakan tidak sesuai/False maka cetak teks `"Kelas tidak ditemukan."`.

- **Struktur Percabangan If/Elif/Else**

Percabangan if/elif/else digunakan ketika ada lebih dari dua pernyataan kondisi. Kata kunci elif artinya else if, fungsinya untuk membuat kondisi/logika tambahan apabila kondisi if dinyatakan tidak sesuai/False maka peryataan akan diteruskan kepada kondisi elif sebelum di teruskan kepada else untuk dieksekusi kode.

Contohnya

```
kode = "Django"

if (kode == "React"):
	print("Pustaka JavaScript untuk membangun antarmuka pengguna.")

elif (kode == "Django"):
	print("Kerangka kerja web untuk perfeksionis dengan tenggat waktu.")

elif (kode == "MongoDB"):
	print("Membangun lebih cepat. Bangun lebih cerdas.")

else:
    print("Kelas tidak ditemukan.")
```

Jika `kode == "React"` kondisi yang dinyatakan tidak sesuai/False maka peryataan akan diteruskan kepada kondisi Elif untuk dieksekusi kode. Jika `kode == "Django"` kondisi yang dinyatakan sesuai/True maka cetak teks `"Kerangka kerja web untuk perfeksionis dengan tenggat waktu."`.

## **Memahami Perulangan**

Perualangan dalam bahasa pemrograman berfungsi menyuruh komputer melakukan sesuatu secara berulang-ulang. Perualangan dalam bahasa pemrograman python, yaitu perulangan dengan `for` dan `while`.


Perulangan `for` disebut counted loop (perulangan yang terhitung), sementara perulangan `while` disebut uncounted loop (perulangan yang tak terhitung). Perbedaannya adalah perulangan `for` biasanya digunakan untuk mengulangi kode yang sudah diketahui banyak perulangannya. Sementara `while` untuk perulangan yang memiliki syarat dan tidak tentu berapa banyak perulangannya.

- **Perulangan For**

Contohnya

```
kode = 10

for lab in range(kode):
    print(lab)
```

Pertama kita menentukan banyak perulangannya `kode = 10`. Variabel `lab` berfungsi untuk menampung indeks, dan fungsi `range()` berfungsi untuk membuat list dengan range dari 0 - 10.

Contoh Lainnya...
```
kode = [1,2,3,4,5,6,7,8,9,10]
for lab in kode:
	print(lab)
```

```
kode = ["React", "Django", "MongoDB"]
for lab in kode:
	print(lab)
```

- **Perulangan While**

Contohnya

```
kode = "Ya"
lab = 0

while(kode == "Ya"):
    lab = lab + 1
    kode = input("Ya atau Tidak ")

print(lab)
```

Pertama menentukan variabel untuk menghitung, dan menentukan kapan perulangan berhenti. Jika pengguna merespon `Tidak` atau selain `Ya` maka perulangan akan terhenti.

Melakukan perulangan dengan while, kemudian menambah satu variabel `lab` setiap kali mengulang. lalu menanyakan kepada pengguna, apakah `Ya atau Tidak`.

Setelah selesai mengulang, cetak berapa kali perulangan tersebut terjadi.

Contoh Lainnya...

```
kode = 0
while (kode < 10):
	print(kode)
	kode = kode + 1
```

## **Memahami Struktur Data List**

List adalah struktur data pada python yang mampu menyimpan lebih dari satu data.

- **Membuat List**

List dapat kita buat seperti membuat variabel biasa, namun nilai variabelnya diisi dengan tanda kurung siku ( `[...]` ).

Contohnya

```
kode = ["React", "Django", "MongoDB"]
print(kode)
```

Apabila listnya memiliki lebih dari satu isi, maka kita bisa memisahkannya dengan koma.

- **Mengambil Nilai List**

List memiliki nomor indeks untuk mengakses data atau isinya. Nomor indeks list selalu dimulai dari nol ( `0` ). Nomor indeks ini yang kita butuhkan untuk mengambil isi dari list.

Contohnya

```
kode = ["React", "Django", "MongoDB"]
print(kode[0])
```

Misalnya kita ingin mengambil isi list dari `kode` dengan isi string `React` maka indeksnya ialah `0`.

## **Memahami Struktur Data Tuple**

Tuple adalah struktur data pada python yang mampu menyimpan lebih dari satu data. Tuple bersifat immutable, artinya isi tuple tidak bisa kita ubah dan hapus.

- **Membuat Tuple**

Tuple dapat kita buat seperti membuat variabel biasa, namun nilai variabelnya diisi dengan tanda kurung lengkung ( `(...)` ).

Contohnya

```
kode = ("React", "Django", "MongoDB")
print(kode)
```

Apabila tuplenya memiliki lebih dari satu isi, maka kita bisa memisahkannya dengan koma.

- **Mengambil Nilai Tuple**

Tuple sama seperti list, tuple juga memiliki nomor indeks untuk mengakses data atau isinya. Nomor indeks tuple selalu dimulai dari nol ( `0` ). Nomor indeks ini yang kita butuhkan untuk mengambil isi dari tuple.

Contohnya

```
kode = ("React", "Django", "MongoDB")
print(kode[0])
```

Misalnya kita ingin mengambil isi tuple dari `kode` dengan isi string `React` maka indeksnya ialah `0`.

## **Memahami Struktur Data Dictionary**

Dictionary adalah struktur data yang bentuknya seperti kamus. Ada kata kunci kemudian ada nilainya. Kata kunci harus unik, sedangkan nilai boleh diisi dengan apa saja.

Contohnya

```
r = {"x": "React", "y": "Django", "l": "MongoDB"}
```

```
r = {
    "x": "React",
    "y": "Django",
    "l": "MongoDB"
}
```

Pada contoh di atas kita membuat sebuah Dictionary `r` dengan isi data `x`, `y` dan `l`. Larutan `x`, `y` dan `l` adalah kunci (key) yang akan kita gunakan untuk mengakses nilai/isi di dalamnya.

- **Membuat Dictionary**

Hal yang wajib ada di dalam pembuatan Dictionary:

` Nama Dictionary

` Kunci/Key

` Nilai/Value

` Buka dan tutupnya menggunakan kurung kurawal.

Antara key dan value dipisah dengan titik dua ( `:` ) dan apabila terdapat lebih dari satu item, maka dipisah dengan tanda koma ( `,` ).

Isi dari Dictionary dapat berupa:

` String

` Integer

` List

` Tuple

` Dictionary

` dsb.

Contohnya

```
r = {
    "x": "Laboratorium",
    "y": ["React", "Django", "MongoDB"],
    "l": {
        "instagram": "1337Syndicate",
        "twitter": "1337Syndicate"
    } 
}
```

- **Mengambil Nilai Dictionary**

Kita sudah tahu cara membuat Dictionary, sekarang bagaimana cara mengaksesnya?

Cara mengaksesnya sama seperti list. Namun kunci yang digunakan bukan angka, melainkan keyword yang sudah kita tentukan di dalam Dictionarynya.

Contohnya

```
r = {
    "x": "Laboratorium",
    "y": ["React", "Django", "MongoDB"],
    "l": {
        "instagram": "1337Syndicate",
        "twitter": "1337Syndicate"
    } 
}

print(r["x"])
print("Kelas", r["y"] [0])
print("Twitter", r["l"] ["twitter"])
```

## **Memahami Fungsi**

Pada pembuatan program yang kompleks dan memiliki banyak fitur, kita diharuskan menggunakan fungsi.

Kenapa memangnya kalau tidak menggunakan fungsi?

Bisa jadi kita akan kerepotan menulis kode programnya, karena banyak yang harus ditulis dan kode akan menjadi sulit dibaca dan dirawat (maintenance).

Dengan fungsi, kita dapat memecah program besar menjadi sub program yang lebih sederhana. Masing - masing fitur pada program dapat kita buat dalam satu fungsi. Pada saat kita membutuhkan fitur tersebut, kita tinggal panggil fungsinya saja.

- **Membuat Fungsi**

Fungsi pada python, dibuat dengan kata kunci `def` kemudian diikuti dengan nama fungsinya.

Contohnya
```
def kode():
    print("React, Django, MongoDB")
```
Sama seperti blok kode yang lain, kita juga harus memberikan identasi untuk menuliskan isi fungsi.

Setelah kita membuat fungsinya kita bisa memanggilnya sesuai dengan nama dari fungsi yang telah kita buat.

```
kode()
```

Contohnya
```
def kode():
    print("React, Django, MongoDB")
kode()
```

- **Fungsi Memanfaatkan Parameter**

Parameter adalah variabel yang menampung nilai untuk diproses di dalam fungsi.

Contohnya
```
def kode(lab):
    print(lab)
```
Kita membuat fungsi `kode` dengan parameter `lab`. Setelah kita membuat fungsi dengan parameternya kita bisa memanggilnya.

```
kode("React, Django, MongoDB")
```

`"React, Django, MongoDB"` merupakan isi atau nilai dari parameter.

Contohnya
```
def kode(lab):
    print(lab)
kode("React, Django, MongoDB")
```

## **Memahami Fungsi Lambda**

Lambda di python adalah sebuah ekspresi untuk membuat fungsi. Lambda sendiri berasal dari teori kalkulus, yakni Lambda Calculus yang dikenalkan oleh Alonzo Church di tahun 1930.

Berkat lambda, kita bisa membuat fungsi tanpa nama atau dikenal juga dengan anonymous function.

- **Membuat Fungsi Lambda**

Lambda digunakan untuk membuat fungsi dalam satu baris ekspresi. Lambda bisa memiliki lebih dari satu argumen atau parameter, tapi hanya bisa memiliki satu ekspresi atau isi.

Contohnya
```
kode = lambda lab: print(lab)
```

Karena fungsi lambda tidak punya nama, jadi kita butuh variabel untuk menyimpan data dan memanggilnya. Ketika kita ingin memanggilnya kita cukup memanggil variabelnya.

```
kode("React, Django, MongoDB")
```

Contohnya

```
kode = lambda lab: print(lab)

kode("React, Django, MongoDB")
```

## **Memahami `*args` dan `**kwargs`**

`*args` dan `**kwargs` sebenarnya adalah sebuah variabel. Variabel ini memiliki kemampuan khusus karena ada tanda bintang ( `*` ) di depannya.

- **Perbedaan `*args` dan `**kwargs`**

Perbedaan yang paling terlihat adalah dari jumlah tanda bintangnya. `*args` menggunakan satu tanda bintang, sedangkan `**kwargs` menggunakan dua tanda bintang. Antara tanda bintang satu dan dua, itu memiliki perbedaan yakni `*` artinya akan membuat parameter menjadi tuple. `**` artinya akan membuat parameter menjadi dictionary.

Saat kita menggunakan `**kwargs` kita diharuskan membuat keyword atau kata kunci ke dalam parameternya.

Contohnya
```
kode(x = "React", y = "Django", l = "MongoDB")
```

- **Membuat `*args`**

Contohnya

```
def kode(*lab):
    print(lab)
kode("React", "Django", "MongoDB")
```

- **Membuat `**kwargs`**

Contohnya

```
def kode(**r):
    print(r)
kode(x = "React", y = "Django", l = "MongoDB")
```

## **Didokumentasi oleh 1337Syndicate.**

Dokumentasi merupakan cara kita untuk membantu diri kita dalam menyelesaikan suatu masalah. Misalnya ketika kita lupa bagaimana penulisan sintaks, struktur, logika dan penyelesaian masalah, maka dari itu dokumentasi berperan penting untuk membantu diri kita, ini adalah cara kita untuk membantu diri kita dalam menyelesaikan masalah.
