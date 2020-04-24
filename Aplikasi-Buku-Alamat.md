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



