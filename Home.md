**Langkah – langkah Membuat Navigasi Pada Angular**

1)Megedit halaman_utama.html yaitu HOME, STUDENT dan TEACHER
2)Membuat halaman HOME melalui Git Bush dari folder project, kemudian menjalankan perintah ng g          component pages/home. /home ini adalah nama directory untuk menyimpan file-file seperti (.html),(.scss),(.ts) dan (.spec.ts) dari halaman HOME
3)Merouting list HOME dibuat untuk menampilkan isi dari home.component.html , home.component.html adalah halaman utama dari halaman HOME.Cara routingnya adalah dengan membuat objek di app-routing-module.ts tentang home.component.html. 
4)Kemudian menambahkan tag <router-outlet></router-outlet> pada halaman_utama.html dari project yang dibuat dan menambahkan routerLink=”/home” pada tag <a></a>. Tag <router-outlet></router-outlet> berguna untuk menampilkan hasil/isi dari home.component.html sedangkan /home pada tag <a></a> berfungsi sebagai directory home.
sebenarnya dalam pembuatan halaman terdapat 2 cara yaitu otomatis dan manual               namun saya menggunakan cara otomatis supaya tidak memakan waktu
5)Dan membuat halaman STUDENT dan TEACHER secara otomatis dengan menggunakan langkah-langkah yang sama seperti langkah 2-4, yang membedakannya adalah nama directorynya.
