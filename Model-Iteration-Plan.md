# Model Iteration Plan
Merupakan model untuk menyusun iterasi secara otomatis berdasarkan faktor prioritisasi user story yaitu faktor dependensi, tingkat kerumitan pengerjaan user stoty, dan priforitas pengerjaan fitur. model yang dibuat berdasarkan data proyek dari azure devops berbasis agile.


## Cara Mengoperasikan Model Iteration Plan

### Perlu diperhatikan:
* Penulisan header berpengaruh pada kesuksesan pengoperasian model, penulisan header kolom dan tabel harap disamakan dengan model
* Letak kolom-baris yang sesuai dengan model dapat memudahkan pengoperasian model iteration plan.


## A. Konfigurasi Kueri di Azure Board
1. Pastikan proyek yang dibuat menggunakan proses Agile
2. Buat kueri di Azure berdasarkan data proyek yang telah dibuat dengan ketentuan:
* Tipe kueri: “**Flat list of work items**”
* Field: "**Work item Type**" 
* Operator: ”**=**”
* Value: "**User story**"
![Konfigurasi Kuery Azure DevOps](https://github.com/user-attachments/assets/f324657f-1f46-4655-9fcf-40cbc144301b)

3. Tambahkan kolom **“Parent”, “Priority” **dan** “Story Point”**
4. Atur urutan kolom dengan urutan sebagai berikut dengan **ID, Parent, Work item Type, Title, Priority, Story points, Assigned To, State**. 

![Penambahan Kolom](https://github.com/user-attachments/assets/6e73f8df-ae27-4d59-aab8-a871d35c689a)

Urutan kolom tersebut sangat penting, karena penggunaan kueri excel dalam menyusun model sangat dipengaruhi oleh susunan kolom pada tabel yang dirujuk.


## B. Integrasi Azure DevOps-Microsoft Excel
1. Install Azure DevOps Office Integration dapat diperoleh di Link: https://visualstudio.microsoft.com/downloads/#other-family
2. Buka microsoft excel, pilih "**Team**"
![Konfigurasi Integrasi](https://github.com/user-attachments/assets/527eaf9d-d48c-49d9-8033-143f4326aa1e)

3. Pilih "**New List**"
![Link server](https://github.com/user-attachments/assets/e5e82704-9448-4de8-afb4-e2fee19330d4)

4. Isikan link project dari azure devops.
5. Pilih nama proyek yang datanya akan dibuat iterasi.
6. Pilih Kueri yang telah dibuat di Azure Devops sebelumnya.
![Link Kueri](https://github.com/user-attachments/assets/e6655495-8d04-4a08-8b16-4449d0c8c54a)

7. Proses Integrasi selesai.



## C. Kueri disisi Excel

### I. Konfigurasi di Excel jika data proyek (Azure DevOps) telah terkoneksi dengan Excel
1. Di microsoft Excel pada Sheet1 pilih "**Team**" -> klik "**Refresh**" untuk memperbarui data proyek
![ss](https://github.com/user-attachments/assets/8a8c9550-541d-4d6d-972c-62fcb2f03e11)
2. Pada sheet "Iteration Plan" klik di bagian tabel work item -> pilih "**Query**" -> klik "**Refresh**"
![iii](https://github.com/user-attachments/assets/935cdeb6-d47b-4a2a-a746-820562148c67)

3. Model iteration secara otomatis akan menampilkan data iterasi.



### II. Konfigurasi di Excel jika menggunakan data proyek baru berbasis agile
Dari hasil integrasi akan tampil daftar work item pada **sheet1**, jika menggunakan proyek baru, maka pada tabel di sheet 1 perlu tambahkan:

### 2.1 Kueri Excel di sheet 1
1. Tambahkan kolom dengan nama "**Dependency (Successor)**" dan "**Story Points to Time**"
2. Tambahkan tabel **Iteration Time (hour)** dan **"Tabel Konversi Story point to time"**
* Untuk kueri sheet 1 dapat dilihat seperti pada gambar dibawah 
![sheet 1](https://github.com/user-attachments/assets/0a240013-8a23-4452-aca1-6bdc72272710)
### 2.2 Menyusun Power kueri
![power kueri](https://github.com/user-attachments/assets/fe918bff-9af1-4f18-a190-db832bde09de)

1. Klik pada bagian tabel
2. Pilih "**Data**"
3. Pilih "**From Table/Range**"
4. Mengurutkan user story dengan melakukan:
* Kolom Dependency (successor) diurutkan secara Descending yaitu dari nilai tertinggi ke nilai terendah. Lakukan dengan klik Dependency (successor) > pilih Sort Descending
* Kolom Story Points diurutkan secara Ascending dari nilai terendah hingga tertinggi. Lakukan dengan klik Story Point > pilih Sort Ascending
* Kolom Parent diurutkan secara Ascending dari ID paling rendah ke ID tertinggi. Lakukan dengan klik Parent > pilih Sort Ascending 
![Power Kueri 1](https://github.com/user-attachments/assets/fe84be3b-38d3-4cdc-80c8-9ea73b43df74)

### 2.3 Kueri Excel di sheet Iteration plan
Sheet Iteration plan merupakan sheet dari hasil power query berdasarkan tabel sheet1
1. Tambahkan tabel "**Sum of Time**"
2. Tambahkan tabel "**Iteration**"
3. Tambahkan tabel "**Iteration Number**"
4. Tambahkan Tabel "**Total Iteration**"
5. Tambahkan Tabel "**Remaining Time**"
6. Tambahkan Tabel "**Project Duration**"

Kueri untuk masing-masing tabel pada sheet "iteration plan" dapat dilihat pada pada gambar dibawah ini:
![query excel](https://github.com/user-attachments/assets/4112f0d5-a20a-4b17-8818-b1c2ac086700)

7. Klik Refresh
8. Model menampilkan iterasi, 
Selesai