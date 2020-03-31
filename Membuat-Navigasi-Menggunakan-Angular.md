
1. membuat halaman utama untuk menampilkan beberapa content yang ada dihalaman berikutnya ada 3 url yaitu home student dan teacher
setting ulang navigasi
dengan perintah 
<ul>
	<li><a>HOME</a></li>
	<li><a>STUDENT</a></li>
</ul>

2. menambahkan urlnya
<ul>
	<li><a href="">HOME</a></li>
	<li><a href="">STUDENT</a></li>
</ul>

3. membuat konten dari peach home dan student
4. membuat halaman menggunakan gitbush
	dengan perintah ng generate component pages/home
	                ng generate component pages/student

5. mengatur routing untuk menampilkan tampilan home dan student
- edit pada file app.routing.module.ts
	{
		path:'home',
		component:HomeComponent
	},
	{
		path:'student',
		component:StudentComponent
	}

6. copy script pada app.module.ts 
	import { HomeComponent } from './pages/home/home.component';
  maka akan ada tampilan 
	Tampilan untuk halaman home...

7. container untuk memanggil desain pages yang dimasukkan
	<router-outlet></router-outlet>

8. membuat router untuk mengarahkan home dan student ke halaman masing-masing
  - menggunakan routerLink
	<ul>
  		<li><a href="" routerLink="/home">HOME</a></li>
  		<li><a href="" routerLink="/student">STUDENT</a></li>
	</ul>

  - memasukkan router dan deklarasi untuk halaman home dan student pada app-routing.module.ts
	import { HomeComponent } from './pages/home/home.component';
	import { StudentComponent } from './pages/student/student.component';

	const routes: Routes = [
	{
		path:'home',
		component:HomeComponent
	},
	{
		path:'student',
		component:StudentComponent
	}
	
	];

	@NgModule({
  		imports: [RouterModule.forRoot(routes)],
  		exports: [RouterModule],
  	 	CommonModule  

  - memasukkan import kedalam dan deklarasi ke dalam app.module.ts
	import { HomeComponent } from './pages/home/home.component';
	import { StudentComponent } from './pages/student/student.component';

	@NgModule({
  		declarations: [
    		AppComponent,
    		HomeComponent,
    		StudentComponent

9. menambahkan nama, nim dan praktikum pada halaman student
  dengan cara edit pada file student.component.html
	<h1> Samuryati </h1>
	<h3>1700016023</h3>

	<ul>
		<li><a>Praktikum 1</a></li>
		<li><a>Praktikum 2</a></li>
		<li><a>Praktikum 3</a></li>
		<li><a>Praktikum 4</a></li>
		<li><a>Praktikum 5</a></li>
		<li><a>Praktikum 6</a></li>
		<li><a>Praktikum 7</a></li>
		<li><a>Praktikum 8</a></li>
		<li><a>Praktikum 9</a></li>
		<li><a>Praktikum 10</a></li>
	</ul>

10. Note:
	- setiap halaman mempunyai satu component dan html
	- component dan halaman baru yang dibuat harus dimasukkan ke dalam modul utama yaitu app.module.ts kemudian setelah diimport didefinisikan ke dalam deklarasi module
	- untuk mengatur url halaman yang dituju menggunakan routing module
	- class AppRoutingModule harus dimasukkan ke dalam module sehingga router bisa mengatir halaman untuk dimasukkan kedalam router-outlet pada html utama

	




