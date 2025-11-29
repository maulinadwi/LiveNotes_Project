# live_notes_project
# Tugas Praktikum
1. Update Feature: Tambahkan fitur edit. Ketika ListTile ditekan (onTap), munculkan formulir yang sudah terisi data lama, dan update data tersebut di Firebase menggunakan perintah .update().

- hasil sebelum ditambahkan data catatn apa pun menampilkan 'belum ada catatan' serta ada tombol "tambah"
- hasil saat menggunakan tanda +, akan mengisi catatn serta judul dari catatan tersebut
  
  <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/bcb06241-43aa-4788-bb70-c54b90b0082b" />

- hasil tampilan setelah membuat catatan tertampil hanya catatan yang dibuat tadi dan tombol hapus , tetapi disitu belum bisa edit pemberi catatan
- 
    <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/d159963a-9c95-4c4d-a571-c9c2d139a93d" />

- setelah menambahkan fitur edit
   yang pertama menggunakan ontipe, untuk membuka form edit dengan cara ditekan, penjelasan: saat item listTile ditekan , maka akan memanggil function _showform() dan dokumen dikirim supaya _showform itu tahu user yang ingin di edit bukan malah tambah baru , maka mengirim document itu form bisa otomatis terisi data yang lama.
  
  <img width="370" height="111" alt="image" src="https://github.com/user-attachments/assets/e9d71f0a-7776-4a41-97fe-59c99b65dca4" />

  yang kedua, munculkan formulir yang sudah terisi data lama, kode digunakan untuk otomatis pakai terisi data lama isi controllernya,
  penjelasan: jika documentSnapshot tidak null maka mode EDIT, dan filed judul dan isi akan langsung terisi data yang lama dari Firebasenjadi pengguna tidak perlua mengubah dari awal hanya update saja
  
  <img width="404" height="70" alt="image" src="https://github.com/user-attachments/assets/20a937d0-25a6-4776-a149-d5fef636c639" />

  yang ketiga, Update data ke Firebase menggunakan .update()
  yang ini digunakan untuk memperbarui dokumen yang sudah ada
  Dokumen ditentukan dari documentSnapshot.id, title dan content itu nanti diganti nilai terbaru dari form dan firebise otomatis  mengupdate tanpa buat yang baru, ketika tombol simpan di tekan di edit data akan dikirim ke 
   
  <img width="275" height="85" alt="image" src="https://github.com/user-attachments/assets/4a5acdc3-1216-4e23-8cd7-baa1e97c4566" />

 hasil tampilan saat update dan edit catatan
 
 <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/faa70854-d303-4f2a-9314-ac603d605831" />

 tampilan saat penambahan catatan baru dan update annya 
 
 <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/8ce2a9d1-ab86-47a1-b78b-c650176c0555" />

 tampilan setelah di update 
 
 <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/325fe51d-9bbe-4c42-b14a-a34c2a6075df" />

 tampilan hasil akhir 
 
 <img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/ccc69edc-a50c-4267-b65a-cada5450c8c2" />

2. Testing: Jalankan aplikasi di 2 device berbeda (Emulator HP Fisik atau 2 Emulator). Buktikan bahwa data tersinkronisasi secara otomatis
   setelah melakukan dan menjalankan aplikasi di dalam 2 device berbeda, hasilnya sudah tersinkronisasi secara otomatis
   
