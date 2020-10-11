Syarat untuk dapat melakukan tutorial ini
* Sudah install nodeJS

# Step Pertama
Jika kalian sudah memenuhi syarat diatas, yang perlu kalian lakukan adalah membuka cmd/git kalian
lalu kalian ketikan
```
npm install express-generator -g
```
Jika terjadi output `npm not found` artinya kalian harus install dlu nodeJS nya , ikuti saja tutorial [disini](https://github.com/vityamashina27/Belajar-Coding/wiki/Installasi-Node-JS)

### Lanjut!
step selanjutnya kalian ketikan code dibawah dalam git/cmd kalian
```
express --view=pug namaProject
```
Disini saya mencontohkan menggunakan **pug** sebagai views nya , tapi jika kalian tidak ingin menggunakan pug, cukup ketikan `express namaProject`

Jika sudah, untuk runningnya kalian hanya perlu mengetik `npm run start` tapi jika terjadi error, maka yg harus kalian lakukan adalah mengetik
```
npm install
> (lalu jika sudah)
npm run start
```
Dan buka pada browser kalian localhost:3000 Done!

## Selesai