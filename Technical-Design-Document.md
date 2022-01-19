# Technical Design Document
## [Coffee Roller]

# Content version history
| Ver | Author | Changes |
|---|---|---|
|0.0|Diffran, Yusuf, Tiffan|Movement|
|0.1|Tiffan|Score|
|0.1|Rijal|Coin|
|0.1|Yusuf|Game Manager|
|0.1|Diffran|Game Over|
|0.2|Diffran|Splash Screen|
|0.2|Rijal|Ground Generator|
|0.2|Yusuf|Shop|
|0.3|Yusuf|Ground Generator(Update)|
|0.3|Yusuf|Shop(Update)|
|0.3|Diffran|Curved Effect|
|0.3|Diffran|VFX|
|0.4|Yusuf|Shop(Update)|
|0.5|Yusuf|Opening Transition|

## 1 Introduction
Coffee Roller adalah sebuah game bergenre endless tunner dimana game menceritakan sebuah biji kopi yang tidak ingin digiling sehingga kabur menggelinding melintasi meja cafe yang berisi barang-barang yang harus dihindari.

### 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama penggemar game endless runner agar dimainkan di sela-sela aktivitas para player.

Tujuan dari game ini adalah mendapatkan score sebanyak-banyaknya dan mengumpulkan coin untuk mengunlock karakter dan mengupgrade power up. Player hanya harus menghindari obstacle yang menghadang serta mendapatkan coin yang nantinya dapat digunakan untuk mengunlock karakter baru dan mengupgrade level power up yang bertujuan untuk membantu player saat bermain.

### 1.2 Project Scope
Pada game ini diimplementasikan fitur-fitur berikut :
* Endless run
* Upgrade Powe Up
* Unlock Character
* Score

## 2 Technical Overview
## 2.1 Target System Requirement
Platform/OS: Android 4.4

RAM: 512MB

### Tools Used
| Users | Tool | Use |
|---|---|---|
|Prog|Unity|Ver 2020.3.19f1|
|Prog|Java SDK|jdk_v1.8 and jre_v1.8|

## Engines & Middleware
Game ini dibuat menggunakan Unity3D game engine.

## File Format
||||
|---|---|---|
|Assets|.png|Image used in game|
|Code script|.cs|Game script|

## File Format
|||
|---|---|
|Platform|Android Mobile|
|Programming Language|C#|

# 3 Technical Feature
## 3.1 Movement
Pada game, fitur ini adalah fitur paling basic dimana player dapat berlari sejauh mungkin/tanpa batas untuk mendapatkan currentcy berupa coin dan mendapatkan score sebanyak-banyaknya.
#### 3.1.1	Implementation 1 – Gameobject Sphere
Gameobject sphere ini berguna untuk menampung/parent asset 3D yang akan diperlihatkan dalam game sehingga sphere akan dibuat transparan. Objek ini akan berotasi dalam X Axis sehingga memiliki efek melaju dengan menonaktifkan rotasi Y dan Z dalam rigidbody.
#### 3.1.2 Selected Implementation
Gameobject Sphere akan digunakan sebagai parent untuk menampung asset 3D dengan efek transparan dengan memberikan efek rotasi ke X axis.
## 3.2 Infinite Track Generator
Pada game, fitur ini berupa generator yang digunakan untuk memproduksi track sehingga player tidak akan jatuh.
#### 3.2.1	Implementation 1 – Object Pooling
Object pooling adalah metode yang digunakan untuk mereuse suatu objek yang akan digunakan berulang-ulang dengan menonaktifkan objek ynag tidak dipakai dan akan diaktifkan kembali saat dipakai dengan tanpa mendestroy objek tersebut.
#### 3.2.2 Selected Implementation
Object pooling akan digunakan karena lebih menghemat cost dari performance yang digunakan sehingga FPS yang didapatkan dapat maksimal.

# 4 Technical Design
## 4.1 Activity Diagaram
![](https://i.ibb.co/27VpzWp/Activity-Diagram-Coffee-Roller-drawio.png)

# 5 Reusable Codes
## 5.1 PlatformTile Script
### 5.1.1 Description
Script ini digunakan untuk mengimplementasikan konsep object pooling pada Ground Generator. Objek yang memiliki script tersebut akan dipanggil ke Ground Generator untuk spawn dengan melihat posisi start dan end dari objeknya.

### 5.1.2 How to Use
Bila ingin membuat track yang baru maka objek track, coin dan power up di atas track harus dimasukkan dalam coinContainer untuk coin dan buffContainer untuk power up.

## 5.2 ObstacleScript
### 5.2.1 Description
Script ini digunakan untuk mengimplementasikan event apa yang harus diekseskusi pada objek obstacle.

### 5.2.2 How to Use
Masukkan script Obstacle ke objek obstacle yang diinginkan.

## 5.3 ShopItem Script
### 5.3.1 Description
Script ini digunakan untuk membuat item pada shop dengan menentukan semua value yang ada.

### 5.3.2 How to Use
Buat objek scriptable object baru dari ShopItem. Kemudian edit semua komponen yang diinginkan.

## 5.4 CharacterScript
### 5.3.1 Description
Script ini digunakan untuk membuat karakter baru dengan menentukan semua value yang ada.

### 5.3.2 How to Use
Masukkan script ini pada karakter dan edit value pada komponen yang diinginkan.