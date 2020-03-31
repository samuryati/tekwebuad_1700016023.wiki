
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


![Screenshot (196)](https://user-images.githubusercontent.com/61130829/78029874-76436c80-738b-11ea-9dbd-a131d15bc93b.png)
![Screenshot (197)](https://user-images.githubusercontent.com/61130829/78029908-822f2e80-738b-11ea-943b-b918169fb928.png)
![Screenshot (198)](https://user-images.githubusercontent.com/61130829/78029935-8bb89680-738b-11ea-9dc9-a0fc4f686fb2.png)
![Screenshot (199)](https://user-images.githubusercontent.com/61130829/78030005-a68b0b00-738b-11ea-9528-bb8fabdbd323.png)
![Screenshot (200)](https://user-images.githubusercontent.com/61130829/78030041-b3a7fa00-738b-11ea-9db2-f319e884b4de.png)
![Screenshot (201)](https://user-images.githubusercontent.com/61130829/78030080-c15d7f80-738b-11ea-8ce9-9eb2d60a89d7.png)
![Screenshot (203)](https://user-images.githubusercontent.com/61130829/78030109-ca4e5100-738b-11ea-953c-e5cbd487888b.png)
![Screenshot (205)](https://user-images.githubusercontent.com/61130829/78030134-d4704f80-738b-11ea-9881-580b26962a9c.png)
![Screenshot (206)](https://user-images.githubusercontent.com/61130829/78030160-dd612100-738b-11ea-9007-963656d512fe.png)
![Screenshot (207)](https://user-images.githubusercontent.com/61130829/78030196-e8b44c80-738b-11ea-9ee7-86315452dff2.png)
![Screenshot (209)](https://user-images.githubusercontent.com/61130829/78030244-f8cc2c00-738b-11ea-8e70-0831f876601e.png)
![Screenshot (234)](https://user-images.githubusercontent.com/61130829/78030314-1600fa80-738c-11ea-844f-fb6c4e239e2a.png)
![Screenshot (235)](https://user-images.githubusercontent.com/61130829/78030333-1ef1cc00-738c-11ea-83ce-42753ac94c44.png)
![Screenshot (236)](https://user-images.githubusercontent.com/61130829/78030361-27e29d80-738c-11ea-86e1-a683b74ce409.png)


	




