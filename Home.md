# **Technical Design Document**
# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **10 September 2021** | 0.0 | Aditya | Initial Document |
| **04 Oktober 2021** | 0.1 | Aditya | Membuat implementasi Firebase, Merilis game berbasis android. |
|
 |
 |
 |
 |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental Game adalah sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

  1.1 _ **Purpose &amp; Objective** _

Incremental Game menargetkan player casual yang dimana tipe pemain yang santai dan hanya memainkannya ketika ada waktu luang, utamanya kepada pemain yang senang dengan game yang dimana harus mengumpulkan, menambahkan dan meningkatkan resource.

  1.2 _ **Project Scope** _

Pada game ini diimplementasikan fitur-fitur sebagai berikut :

- Gold Coin yang menjadi objek utama dalam game
- Resource Gold bertambah otomatis setiap detiknya sesuai Level
- Tap Gold Coin Screen untuk mendapatkan tambahan resource gold
- Meningkatkan level ketika resource gold cukup
- Setelah Resource Gold dan level cukup, maka akan meng-unlock kategori level baru
- Semakin besar level dan kategori maka Resource Gold yang didapat semakin banyak

2. **Technical Overview**
  2.1 _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API Level 16

**RAM** : 512MB

  2.2 _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Prog** | _Unity_ | **Ver 2018 3.3f1** |
| **Prog** | _Visual Studio_ 2017 _Community_ | **Ver 2017** |

  2.3 _ **Engines &amp; Middleware** _

Dalam Game ini akan dibuat dengan menggunakan Unity2D Game Engine. Dalam implementasinya menggunakan image, text dan beberapa button untuk meningkatkan level player.

  2.4 _ **File Format** _

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Image user in game |
| **Code Script** | .cs | Game Script |

  2.5 _ **Technical Code** _
    2.5.1 **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform :** | Android Mobile |
| **Programming Language :** | C# |

3. **Technical Feature**
  3.1 _ **Tap Area &amp; Tap Text** _

Pada game objek ini terdapat Gold Coin yang berada dalam Canvas, yang dimana dalam panel ini player bisa men-tap area itu akan muncul tap text sebanyak berapa Gold yang didapatkan dan menambahkannya ke Gold Info.

    3.1.1 **Implementation**

Pada area Gold Coin yang ada pada game akan dijadikan sebagai Game Object dan diberikan image, yang dimana area tersebut akan untuk men-tap player untuk mendapatkan resource Gold tambahan. Dan untuk tap text dengan memberi Game Object text yang akan muncul pada koordinat player men-tap pada area tersebut

    3.1.2 **Program**

Dengan membuat script untuk menjadikan area Gold Coin menjadi dapat di-tap oleh player dengan menambahkan EventSystem pada Unity.Engine dan memberi perintah ketika area tersebut di tap maka akan menambahkan resource Gold untuk player. Dan membuat script untuk membuat tap text yang mengambil data koordinat tap yang telah dilakukan dan menampilkan text Gold yang didapatkan.

    3.1.3 **Selected Implementation**

Dengan menambahkan Game Object sebagai tap area ditambah dengan memprogram script yang dimana ketika mendeteksi tap yang ada di area tersebut maka akan menambahkan resource Gold yang kita punya. Dan dengan mendeteksi area tap yang dilakukan oleh player untuk mengambil data koordinat tersebut, lalu kemudian memunculkan text Gold yang didapatkan oleh player.

  3.2. _ **Upgrade Level &amp; Achievement Pop Up** _

Pada Upgrade Level ini menggunakan Button yang dimana apabila resource Gold mencukupi dan juga levelnya maka dapat ditekan sehingga akan meningkatkan level dan juga kategori player, sehingga akan meningkatkan resource Gold yang didapat tiap detik ataupun tap yang dilakukan player. Dan ketika player telah mendapatkan level kategori baru maka akan muncul achievement pop up pada area bawah tap area.

    3.2.1 **Implementation**

Membuat button yang dimana akan bisa ditekan ketika player memenuhi persyaratan baik dari resource Gold dan Level player. Dan membuat Pop Up text yang akan muncul ketika player mendapatkan level kategori baru semisal menjadi manager atau yang lain-lain.

    3.2.2 **Program**

Dengan membuat script untuk ketika Button telah bisa ditekan dan ketika level ditingkatkan maka header, title dan unlock kategori baru apabila memenuhi persyaratan. Lalu untuk untuk pop up text dengan mendeteksi apabila player telah mendapatkan level kategori baru maka akan otomatis memunculkan pop up bahwa player telah mendapatkan level kategori baru.

    3.3.3 **Selected Implementation**

Dengan mendeteksi resource Gold yang dimiliki player, maka Button akan otomatis dapat ditekan ketika memenuhi resource yang diperlukan. Dan untuk mendapatkan level katgori baru player harus memenuhi kembali resource dan beberapa kategori level sebelum mendapatkan level kategori yang baru.

4. **Technical Design**

4.1 _ **Class Diagram** _

![](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/blob/d5cbd11ac66fea5b906c2f02a8a3522b647e3125/Diagram/Class%20Diagram.png)

4.2 _ **Activity Diagram** _

![](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/blob/d5cbd11ac66fea5b906c2f02a8a3522b647e3125/Diagram/Activity%20Diagram.png)

5. **Administrative Data**
  
5.1 _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP | - | - |
| Domain name | - | - |
| Username | - | - |
| Password | - | - |

  5.2 _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP | - | - |
| Domain name | - | - |
| Server username | - | - |
| Server password | - | - |
| DB username | - | - |
| DB password | - | - |

5.3 _ **Storage** _

| Item | Value | Note |
| --- | --- | --- |
| Package Name | com.dilo.incrementalgame | - |
| Location | gs://dilo---incremental-game-8ea1d.appspot.com/eca43e9415be9bdff588f19dd47d1c36 | - |
| Username | - | - |
| Password | - | - |

6. **Reusable Codes**

6.1. _ **Modul A** _
    
6.1.1 **Description**

6.1.2 **How to Use**

7. **Other Notes**

_Notes lain yang perlu dicatat dalam project yang ada._
