Langkah-langkah:
#Memulai angular
1. Membuat folder baru dengan perintah  ng new buku-alamat
2. Masuk ke dalam folder buku alamat menggunakan GitBush dengan perintah : cd buku-alamat
3. Kemudian menjalankan aplikasi dengan perintah : ng serve -o
4. Sebelum menjalankan aplikasi terlebih dahulu menjalankan xampp
Note: 
File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
• app-routing-module.ts untuk mengatur navigasi.
• app.component.css untuk membuat style desain user interface
• app.component.html untuk membuat desain user interface.
• app.component.spec.ts
• app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
• app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.
5. Mengganti Welcome dengan nama 1700016023 Sistem Informasi UAD pada script 305
6. Membuat file  module app-routing.module dengan perintah berikut: ng generate module app-routing --flat --module-app
7. Menghapus sebagian script yang tidak perlu ditampilkan pada aplikasi buku

#Memasang Template
1. ng add @angular/material
2. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul material desain 
3. Memasukkan komponen desain pada app.component.html

#Membuat Desain UI
#Membuat Toolbar
1. menambahkan CSS pada file app.component.css dengan perintah berikut: .spacer {
	flex-grow: 1;
        }
2. menambahkan modul komponen Button pada app.module.ts dengan perintah berikut: import {MatToolbarModule} from '@angular/material/toolbar';
import {MatButtonModule} from '@angular/material/button';

- imports: [
BrowserModule,
AppRoutingModule,
BrowserAnimationsModule,
MatToolbarModule,   
MatButtonModule,
MatCardModule,
]
3. menambahkan button pada app.component.html didalam Toolbar menggunakan perintah berikut: <mat-toolbar color="primary">
<span>
Aplikasi Buku Alamat
</span>
<span class="spacer"></span>
<button mat-button>Tambah Alamat</button>
</mat-toolbar>

#Membuat Card Daftar Alamat
1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts : import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';

imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]

2. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. perlu menambahkan gambar dengan nama file avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat
dengan perintah berikut: 
<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Samuryati </h3>
      <h3 matLine> Dompu, Nusa Tenggara Barat </h3>
      <p matLine>
        <span> samuryati1700016023@webmail.uad.ac.id </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>

3. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah
dengan perintah berikut:
.container{
padding: 40px 100px 50px 100px;
}

#Membuat List Menu
1. menambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini 
- Pada app.module.ts

import {MatMenuModule} from '@angular/material/menu';

@NgModule({
  ...
  imports: [
    ...
    MatMenuModule
  ],

- pada app.component.html
<mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Samuryati </h3>
      <h3 matLine> Dompu, Nusa Tenggara Barat </h3>
      <p matLine>
        <span> samuryati1700016023@webmail.uad.ac.id </span>           
      </p>  
      <mat-list>
        <mat-list-item>
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu" >
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
          </mat-menu>
        </mat-list-item>
    </mat-list>         
    </mat-list-item>
#Dialog Penambahan Alamat
1. menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
import {MatDialogModule} from '@angular/material/dialog';
 import {MatFormFieldModule} from '@angular/material/form-field';
 import {MatInputModule} from '@angular/material/input';
 ...
 @NgModule({
  ...
  imports: [
    ...
    MatDialogModule,
    MatFormFieldModule,
    MatInputModule,
    ...
  ],
2. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut ng generate component tambah-a
3. file diatas akan membuat beberapa file secara otomatis
4. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts
5. menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
  TambahAlamatComponent
 ]
6. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html
<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput >
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
  </mat-dialog-actions>

7. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts
import { Component } from '@angular/core';

//import modul dialog
import { MatDialog, MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
//import halaman dialog yang sudah dibuat pada tahap sebelumnya
import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
import { DetailAlamatComponent } from './detail-alamat/detail-alamat.component';
import { DialogKonfirmasiComponent } from './dialog-konfirmasi/dialog-konfirmasi.component';
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  
  conscructor(
  public dialog:MatDialog,
  public api:ApiService, //menambahkan variabel dialog
  ){
  	this.getData();
  }
  //fungsi untuk menampilkan dialog penambahan alamat baru

  dataAlamat:any=[];
  getData()
  {
  	this.api.baca().subscribe(res => {
  		this.dataAlamat=res;
  	});
  }

  buatAlamat()
  {
  	const dialogRef = this.dialog.open(TambahAlamatComponent, {
			width: '450px',  
			data:null    
		});
		dialogRef.afterClosed().subscribe(result => {
			console.log('Dialog ditutup');     
		});
 
  }

8. Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat(). dengan perintah:
<button mat-button (click)="buatAlamat()">Tambah Alamat</button>

#Dialog Detail Alamat
1. membuat  komponen baru dengan menuliskan perintah berikut ini pada terminal:  ng generate component detail-alamat
2. menambahkan kode HTML berikut ini pada detail-alamat.component.html:

<h3 mat-dialog-title>Haryanto Effendi</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>087730300127</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>email@domain.com</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>Jl. Gaza no 34</h3>
        <p mat-line>Kota Yogyakarta</p>
        <p mat-line>Daerah Istimewa Yogyakarta</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>

3. menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts
providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
  TambahAlamatComponent,
  DetailAlamatComponent,
  ]
4. menambahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
//membuka dialog detail alamat
  detailAlamat()
	  {
	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }

5. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu
<button mat-menu-item (click)="detailAlamat()">Detail</button>

#Membuat Dialog Konfirmasi Hapus Data
1. membuat komponen dialog-konfirmasi menggunakan perintah berikut ini:
ng g c dialog-konfirmasi
2. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
],
  providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
  TambahAlamatComponent,
  DetailAlamatComponent,
  DialogKonfirmasiComponent,
  ]
3. Import komponen DialogKonfirmasiComponent pada app.component.ts dan menambahkan fungsi untuk menampilkan dialog
konfirmasiHapus()
{
	const dialogRef = this.dialog.open(DialogKonfirmasiComopnent, {
		width: '450px',
	});
	dialogRef.afterClosed().subscribe(result => {
		if(result == true)
		{
			console.log('Menghapus data');
		}
	});
}

4.  menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html
 <div mat-dialog-content>   
<p>Apakah Anda yakin akan menghapus data?</p>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="warn" (click)="konfirmasi()">Ya, hapus!</button>
</mat-dialog-actions>


Hasil Tangkapan Layar

![1](https://user-images.githubusercontent.com/61130829/80219493-c0f39400-866c-11ea-87d7-d5b0f685d828.png)
![2](https://user-images.githubusercontent.com/61130829/80219541-d23ca080-866c-11ea-8319-bf30a984200b.png)
![3](https://user-images.githubusercontent.com/61130829/80220115-93f3b100-866d-11ea-9b59-c43a4e5bdc19.png)
![4](https://user-images.githubusercontent.com/61130829/80220138-99e99200-866d-11ea-962d-6ccede66346e.png)
![5](https://user-images.githubusercontent.com/61130829/80220149-9f46dc80-866d-11ea-9115-b1592a174d62.png)
![6](https://user-images.githubusercontent.com/61130829/80220200-b1287f80-866d-11ea-8a9a-a012b1d25aa1.png)
![7](https://user-images.githubusercontent.com/61130829/80220216-b5ed3380-866d-11ea-962f-bd61c07cda2e.png)
![8](https://user-images.githubusercontent.com/61130829/80220243-bb4a7e00-866d-11ea-8487-805fa70eed3a.png)
![9](https://user-images.githubusercontent.com/61130829/80220256-c00f3200-866d-11ea-991c-71444ba34ecc.png)
![10](https://user-images.githubusercontent.com/61130829/80220283-c69da980-866d-11ea-851b-4ecb62c8ce75.png)

![Capture](https://user-images.githubusercontent.com/61130829/80220725-796e0780-866e-11ea-809f-e15c28942018.PNG)
![Capture01](https://user-images.githubusercontent.com/61130829/80220670-62c7b080-866e-11ea-8c98-7d99f8927ef2.PNG)
![Capture02](https://user-images.githubusercontent.com/61130829/80220743-825ed900-866e-11ea-886a-64d7e4c2249d.PNG)
![Capture03](https://user-images.githubusercontent.com/61130829/80220774-8d196e00-866e-11ea-8e6a-bb9938a0226e.PNG)
![Capture04](https://user-images.githubusercontent.com/61130829/80220794-93a7e580-866e-11ea-88bd-52801c4ee196.PNG)
![Capture05](https://user-images.githubusercontent.com/61130829/80220816-9a365d00-866e-11ea-9914-a463b458542a.PNG)
![Capture06](https://user-images.githubusercontent.com/61130829/80220834-a3272e80-866e-11ea-8559-357845d5fffb.PNG)
![Capture077](https://user-images.githubusercontent.com/61130829/80220855-a9b5a600-866e-11ea-863b-c2ec58356d8c.PNG)
![Capture088](https://user-images.githubusercontent.com/61130829/80220865-afab8700-866e-11ea-9847-c1e1ac12730a.PNG)
![Capture099](https://user-images.githubusercontent.com/61130829/80220890-b5a16800-866e-11ea-9b1e-6d3f54fa0814.PNG)
![Capture010](https://user-images.githubusercontent.com/61130829/80220907-bb974900-866e-11ea-8d35-5f3335adcb71.PNG)

![01](https://user-images.githubusercontent.com/61130829/80220470-167c7080-866e-11ea-8636-81db21ddef3c.PNG)
![02](https://user-images.githubusercontent.com/61130829/80220491-1e3c1500-866e-11ea-9885-e1dddd5dddfe.PNG)
![03](https://user-images.githubusercontent.com/61130829/80220945-c7830b00-866e-11ea-95d7-44c9bc4768e6.PNG)
![04](https://user-images.githubusercontent.com/61130829/80220967-cfdb4600-866e-11ea-8c0b-74f3707b1866.PNG)
![05](https://user-images.githubusercontent.com/61130829/80221020-e41f4300-866e-11ea-9a34-361735b2c62d.PNG)
![06](https://user-images.githubusercontent.com/61130829/80221039-e84b6080-866e-11ea-8078-351a5561553f.PNG)
![07](https://user-images.githubusercontent.com/61130829/80221056-eed9d800-866e-11ea-9108-26079621c965.PNG)
![08](https://user-images.githubusercontent.com/61130829/80221066-f26d5f00-866e-11ea-97bc-1d02ad4d4c9c.PNG)
![09](https://user-images.githubusercontent.com/61130829/80221075-f7321300-866e-11ea-89ca-fc759eeeb396.PNG)
![10](https://user-images.githubusercontent.com/61130829/80221085-fd27f400-866e-11ea-81fd-f6bd92f9b8d4.PNG)
![11](https://user-images.githubusercontent.com/61130829/80221109-05802f00-866f-11ea-99ad-784d3ee5c747.PNG)
![12](https://user-images.githubusercontent.com/61130829/80221122-0c0ea680-866f-11ea-960e-a5f006287100.PNG)
![13](https://user-images.githubusercontent.com/61130829/80221139-1335b480-866f-11ea-91d4-aafe7e6a2e26.PNG)
![14](https://user-images.githubusercontent.com/61130829/80221181-1d57b300-866f-11ea-9e34-a637e33be368.PNG)
![15](https://user-images.githubusercontent.com/61130829/80221202-247ec100-866f-11ea-9d4d-d316e8916d9e.PNG)
![16](https://user-images.githubusercontent.com/61130829/80221215-29dc0b80-866f-11ea-9728-faf6e9c537ed.PNG)
![17](https://user-images.githubusercontent.com/61130829/80221232-2ea0bf80-866f-11ea-89d2-bd7b895ad5e6.PNG)
![18](https://user-images.githubusercontent.com/61130829/80221248-33fe0a00-866f-11ea-90f2-496006d20793.PNG)
![19](https://user-images.githubusercontent.com/61130829/80221261-395b5480-866f-11ea-9653-35722b61a6ee.PNG)
![20](https://user-images.githubusercontent.com/61130829/80221275-3e200880-866f-11ea-8c86-c4937811f2ec.PNG)
![21](https://user-images.githubusercontent.com/61130829/80221292-45471680-866f-11ea-8f45-fd91753ac83b.PNG)
![22](https://user-images.githubusercontent.com/61130829/80221316-4c6e2480-866f-11ea-9bc5-2d95ff38d2e4.PNG)
![23](https://user-images.githubusercontent.com/61130829/80221330-52fc9c00-866f-11ea-8c94-4a0c155ef8be.PNG)
![24](https://user-images.githubusercontent.com/61130829/80221343-5859e680-866f-11ea-8508-a6cc0dda9b94.PNG)
![25](https://user-images.githubusercontent.com/61130829/80221359-5e4fc780-866f-11ea-97f8-6ed589f5094d.PNG)
![26](https://user-images.githubusercontent.com/61130829/80221373-63ad1200-866f-11ea-837e-1d026db3bf07.PNG)
![27](https://user-images.githubusercontent.com/61130829/80221391-6a3b8980-866f-11ea-85f2-da85b8ba902b.PNG)
![28](https://user-images.githubusercontent.com/61130829/80221413-71629780-866f-11ea-837f-9523f7e3ccb8.PNG)


![1](https://user-images.githubusercontent.com/61130829/80221431-7aebff80-866f-11ea-9e05-da06342d8db6.PNG)
![2](https://user-images.githubusercontent.com/61130829/80221439-7fb0b380-866f-11ea-906f-3b195d3ff298.PNG)
![3](https://user-images.githubusercontent.com/61130829/80221449-83dcd100-866f-11ea-834b-b6cd648c6fc2.PNG)
![4](https://user-images.githubusercontent.com/61130829/80221465-88a18500-866f-11ea-9083-adc7fe8594f6.PNG)
![5](https://user-images.githubusercontent.com/61130829/80221483-8dfecf80-866f-11ea-8daf-f2f8247ea75c.PNG)
![6](https://user-images.githubusercontent.com/61130829/80221499-922aed00-866f-11ea-821e-3fdadd298645.PNG)
![7](https://user-images.githubusercontent.com/61130829/80221521-98b96480-866f-11ea-9e66-5e25a424fb54.PNG)
![8dua](https://user-images.githubusercontent.com/61130829/80221536-9e16af00-866f-11ea-9d0b-06f0ddacfe7a.PNG)


![1](https://user-images.githubusercontent.com/61130829/80221554-a7a01700-866f-11ea-9dee-d365b47f5513.PNG)
![2](https://user-images.githubusercontent.com/61130829/80221569-acfd6180-866f-11ea-872e-b7e8f03c8273.PNG)
![3](https://user-images.githubusercontent.com/61130829/80221584-b1297f00-866f-11ea-8bb6-8c81b7007034.PNG)
![4 dua](https://user-images.githubusercontent.com/61130829/80221594-b5559c80-866f-11ea-94f4-21e3f69c9cd3.PNG)
![5](https://user-images.githubusercontent.com/61130829/80221609-bab2e700-866f-11ea-8c6d-57c5d2de7e92.PNG)
![6](https://user-images.githubusercontent.com/61130829/80221619-bf779b00-866f-11ea-99be-dbee4f5862c5.PNG)
![7](https://user-images.githubusercontent.com/61130829/80221623-c3a3b880-866f-11ea-8339-7b1ab919813c.PNG)
![8](https://user-images.githubusercontent.com/61130829/80221636-c7cfd600-866f-11ea-8a95-e8e977e2c4dd.PNG)


Pengalaman selama membuat Buku Alamat
1. susah memecahkan saat ada yang error dan sampai mendekati batas pengumpulan error dari Membuat Card Daftar Alamat sampai Dialog Detail Alamat, selebih dari itu belum dikerjakan semua kendalanya saya belum terlalu memahami materinya, kuota internet yang susah didapat dan jaringan yang lelet
2. Saya jadi lebih paham cara menggunakan github seperti mengupload gambar pada wiki dan memasukkan project ke dalam github (push)






