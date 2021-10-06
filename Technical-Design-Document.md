# **Technical Design Document**
# **[Incremental Game]**

## **Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **10 September 2021** | 0.0 | Aditya | Initial Document |
| **04 Oktober 2021** | 0.1 | Aditya | Membuat implementasi Firebase, Merilis game berbasis android. |

**Table of Content**

[Template Version history](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#incremental-game)

[Content version history](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#content-version-history)

[Table of Content](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#content-version-history)

[1 Introduction](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#1-introduction)

[1.1 Purpose & Objective](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/_edit#11-purpose--objective)

[1.2 Project Scope](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#12-project-scope)

[2 Technical Overview](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#2-technical-overview)

[2.1 Target System Requirements](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#21-target-system-requirements)

[2.2 Tools Used](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#22-tools-used)

[2.3 Engines &amp; Middleware](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#23-engines--middleware)

[2.4 File Format](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#24-file-format)

[2.5 Technical Code](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#25-technical-code)

[3 Technical Feature](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#3-technical-feature)

[3.1 Tap Area & Tap Text](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/_edit#31-tap-area--tap-text)

[3.2 Upgrade Level & Achievement Pop Up](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#32-upgrade-level--achievement-pop-up)

[4 Technical Design](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#4-technical-design)

[4.1 Class Diagram](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#41-class-diagram)

[4.2 Activity Diagram](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#42-activity-diagram)

[5 Administrative Data](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#5-administrative-data)

[5.1 Server](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#51-server)

[5.2 Database](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#52-database)

[5.3 Storage](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/wiki/Home/#53-storage)

[6 Reusable Codes](about:blank)

[6.1 Module](about:blank)

[6.2 Module](about:blank)

[7 Other Notes](about:blank)

## 1. **Introduction**

Incremental Game adalah sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

  ### 1.1 **Purpose &amp; Objective**

Incremental Game menargetkan player casual yang dimana tipe pemain yang santai dan hanya memainkannya ketika ada waktu luang, utamanya kepada pemain yang senang dengan game yang dimana harus mengumpulkan, menambahkan dan meningkatkan resource.

  ### 1.2 **Project Scope**

Pada game ini diimplementasikan fitur-fitur sebagai berikut :

- Gold Coin yang menjadi objek utama dalam game
- Resource Gold bertambah otomatis setiap detiknya sesuai Level
- Tap Gold Coin Screen untuk mendapatkan tambahan resource gold
- Meningkatkan level ketika resource gold cukup
- Setelah Resource Gold dan level cukup, maka akan meng-unlock kategori level baru
- Semakin besar level dan kategori maka Resource Gold yang didapat semakin banyak

## 2. **Technical Overview**
  
  ### 2.1 **Target System Requirements**

**Platform/OS** : Android 4.1 API Level 16

**RAM** : 512MB

  ### 2.2 **Tools Used** 

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Prog** | _Unity_ | **Ver 2018 3.3f1** |
| **Prog** | _Visual Studio_ 2017 _Community_ | **Ver 2017** |

  ### 2.3 **Engines &amp; Middleware** 

Dalam Game ini akan dibuat dengan menggunakan Unity2D Game Engine. Dalam implementasinya menggunakan image, text dan beberapa button untuk meningkatkan level player.

  ### 2.4 **File Format**

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Image user in game |
| **Code Script** | .cs | Game Script |

  ### 2.5 **Technical Code**

    2.5.1 **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform :** | Android Mobile |
| **Programming Language :** | C# |

## 3. **Technical Feature**

  ### 3.1 **Tap Area &amp; Tap Text**

Pada game objek ini terdapat Gold Coin yang berada dalam Canvas, yang dimana dalam panel ini player bisa men-tap area itu akan muncul tap text sebanyak berapa Gold yang didapatkan dan menambahkannya ke Gold Info.

    3.1.1 **Implementation**

Pada area Gold Coin yang ada pada game akan dijadikan sebagai Game Object dan diberikan image, yang dimana area tersebut akan untuk men-tap player untuk mendapatkan resource Gold tambahan. Dan untuk tap text dengan memberi Game Object text yang akan muncul pada koordinat player men-tap pada area tersebut

    3.1.2 **Program**

Dengan membuat script untuk menjadikan area Gold Coin menjadi dapat di-tap oleh player dengan menambahkan EventSystem pada Unity.Engine dan memberi perintah ketika area tersebut di tap maka akan menambahkan resource Gold untuk player. Dan membuat script untuk membuat tap text yang mengambil data koordinat tap yang telah dilakukan dan menampilkan text Gold yang didapatkan.

    3.1.3 **Selected Implementation**

Dengan menambahkan Game Object sebagai tap area ditambah dengan memprogram script yang dimana ketika mendeteksi tap yang ada di area tersebut maka akan menambahkan resource Gold yang kita punya. Dan dengan mendeteksi area tap yang dilakukan oleh player untuk mengambil data koordinat tersebut, lalu kemudian memunculkan text Gold yang didapatkan oleh player.

  ### 3.2. **Upgrade Level &amp; Achievement Pop Up**

Pada Upgrade Level ini menggunakan Button yang dimana apabila resource Gold mencukupi dan juga levelnya maka dapat ditekan sehingga akan meningkatkan level dan juga kategori player, sehingga akan meningkatkan resource Gold yang didapat tiap detik ataupun tap yang dilakukan player. Dan ketika player telah mendapatkan level kategori baru maka akan muncul achievement pop up pada area bawah tap area.

    3.2.1 **Implementation**

Membuat button yang dimana akan bisa ditekan ketika player memenuhi persyaratan baik dari resource Gold dan Level player. Dan membuat Pop Up text yang akan muncul ketika player mendapatkan level kategori baru semisal menjadi manager atau yang lain-lain.

    3.2.2 **Program**

Dengan membuat script untuk ketika Button telah bisa ditekan dan ketika level ditingkatkan maka header, title dan unlock kategori baru apabila memenuhi persyaratan. Lalu untuk untuk pop up text dengan mendeteksi apabila player telah mendapatkan level kategori baru maka akan otomatis memunculkan pop up bahwa player telah mendapatkan level kategori baru.

    3.3.3 **Selected Implementation**

Dengan mendeteksi resource Gold yang dimiliki player, maka Button akan otomatis dapat ditekan ketika memenuhi resource yang diperlukan. Dan untuk mendapatkan level katgori baru player harus memenuhi kembali resource dan beberapa kategori level sebelum mendapatkan level kategori yang baru.

## 4. **Technical Design**

  ### 4.1 **Class Diagram**

![](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/blob/3ea9bc018813d1fbcbd7d7a6927c8e0b2b8a0032/Diagram/Class%20Diagram.jpg)

  ### 4.2 **Activity Diagram**

![](https://github.com/AdityaCipta/Incremental-Game-with-Implement-Firebase/blob/3ea9bc018813d1fbcbd7d7a6927c8e0b2b8a0032/Diagram/Activity%20Diagram.jpg)

## 5. **Administrative Data**
  
  ### 5.1 **Server**

| Item | Value | Note |
| --- | --- | --- |
| Host IP | - | - |
| Domain name | - | - |
| Username | - | - |
| Password | - | - |

  ### 5.2 **Database**

| Item | Value | Note |
| --- | --- | --- |
| Host IP | - | - |
| Domain name | - | - |
| Server username | - | - |
| Server password | - | - |
| DB username | - | - |
| DB password | - | - |

  ### 5.3 **Storage**

| Item | Value | Note |
| --- | --- | --- |
| Package Name | com.dilo.incrementalgame | - |
| Location | gs://dilo---incremental-game-8ea1d.appspot.com/eca43e9415be9bdff588f19dd47d1c36 | - |
| Username | - | - |
| Password | - | - |

## 6. **Reusable Codes**

  ### 6.1. **Modul A**
    
    6.1.1 **Description**

    6.1.2 **How to Use**

## 7. **Other Notes**

_Notes lain yang perlu dicatat dalam project yang ada._
