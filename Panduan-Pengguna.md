## Instalasi plugin pada QGIS secara langsung

Batas minimum sistem

  - **QGIS 3.10 A Coruna LTR**

Berikut langkah-langkah untuk menginstal plugin di QGIS

1. Unduh fail pada link berikut [main.zip](https://github.com/panickspa/SimilarityPlugin/archive/refs/heads/main.zip) pada sebuah <i>directory</i>
2. Buka aplikasi QGIS
3. Klik Menu *Plugins* pada menu bar

<div align="center">
<img src="uploads/db49312a38f98846a2783260826384e2/image.png"/>
</div>

4. Klik menu *Manage and Install Plugins...*

<div align="center">
<img src="uploads/91f6e0928694e806a3c1e1c6585a3296/image.png)"/>
</div>

5. Pilih dan klik *Install from Zip section*

<div align="center">
<img src="uploads/18c153a368b85ff528c953b41c6a40a7/image.png"/>
</div>

6. Klik tombol <img src="uploads/7bbdff1818aa2193bc9d46cda71f3d6e/image.png"/>
7. Cari fail instalasi plugin pada step pertama.
8. Klik tombol *Install Plugin*

<div align="center">
<img src="uploads/7ec6af98405d8004e370ff0aa862d36a/image.png"/>
</div>

9. Pindah pada *Installed Section* dengan mengkliknya lalu mencentang kotak yang berada disebelah kiri *Calculate Similarity Map*

<div align="center">
<img src="uploads/1851181da2b6047918829b6b938b73f7/image.png"/>
</div>

10. **Plugin siap digunakan !!!**

## Cara Penggunaan Plugin

Plugin ini akan berada pada *menu bar* *Vector > Calculate Similarity Map > Check Similarity*

<div align="center">
<img src="uploads/718c5c233c699148346fbfca67e93293/image.png"/>
</div>

Anda dapat menggunakan fail yang berada pada tautan ini [sample.zip](https://git.stis.ac.id/pandu1881/similarity-plugin/-/raw/master/sample.zip) untuk mencobanya. Anda dapat memilih layer pada *combo box* *Select Layer 2* dan *combo box* *Select Layer 2* pada *input section*. Metode untuk pemeriksaan dapat dipilih pada *combo box* *method*. Jika anda memilih *Wilkerstat Method*, katak berlabel *Merge Center* akan aktif. Jika hal tersebut tercentang, proses kalkulasi akan menggeser geometri ke tengah geometri yang sesuai.

<div align="center">
<img src="uploads/3469def04e15cc35cfa2d4b5c3b38ef5/InputSection.png"/>
</div>

Anda dapat mengedit ambang batas pada menu *Treshold*, radius pergeseran peta pada menu *KNN Radius* (if you useing NN Method), nama attribut skor yang didapat pada tabel attribut dan nama belakang dari *layer* hasil pemeriksaan. Harap isikan *Treshold* dalam **persentil**.

<div align="center">
<img src="uploads/0b4225586e36a12628e329b92e5b1ab8/OutputSection.png"/>
</div>

Setelah anda mengisikan semua opsi, anda dapat melakukan klik tombol **Calculate** <img src="uploads/8809206cb30f46d730020bcfb1a934ba/image.png"/>. Setelah pemeriksaan selesai, anda dapat menyimpan dengan mengklik tombol **Save** <img src="uploads/4fae88aaf29832a2d42f6fe9d1ea3d90/image.png"/> untuk menyimpannya pada *QGIS Project*.

<div align="center">
<img src="uploads/7d11bd599f79bd00c3a0bdcbafa6d46e/ExcecutionSection.png"/>
</div>

Setelah pemeriksaan selesai, anda dapat melihat hasilnya pada *preview section* juga sebelum menyimpan hasilnya di *QGIS project*.

<div align="center">
<img src="uploads/d82c3df65bb9d4937d450407167716b5/PreviewSection.png"/>
</div>

### Cara Penggunaan Modul Raster

Similarity Plugin mendukung penghitungan *Mapcurves Similarity* (Goodness-of-Fit) secara langsung pada dataset **Raster**. Ini memungkinkan perbandingan antar sel (cell-by-cell) pada layer raster yang bersifat kontinu maupun kategorikal.

1. **Pilih Layer Input**
   Pada bagian Input, pilih raster pertama pada "Layer 1" dan raster kedua pada "Layer 2". 

2. **Pilih Metode (Algorithm)**
   Pada menu dropdown Algorithm, pilih **Raster**.

3. **Atur Parameter**
   - **Threshold (Toleransi)**: Untuk data raster kontinu, ini menentukan toleransi pencocokan *fuzzy*. Dua nilai piksel dianggap "cocok" jika selisih absolut keduanya kurang dari atau sama dengan toleransi ini. Untuk pencocokan eksak (contoh: data kategorikal), isi dengan nilai 0.
   - **Metode Resampling (Resampling Method)**: Jika dua raster memiliki ukuran piksel yang berbeda, plugin akan otomatis menyelaraskannya (*resampling*). Anda dapat memilih antara *Nearest*, *Bilinear*, dan *Cubic*.

4. **Fitur Lanjutan**
   - **Pemrosesan Berbasis Blok (Block-Based Reading)**: Modul raster memproses dataset besar secara efisien dalam potongan blok untuk mencegah penggunaan memori komputer yang berlebihan.
   - **Penanganan NODATA**: Piksel yang merupakan NODATA pada salah satu raster akan diabaikan secara otomatis.
   - **Mode Multi-band / RGB**: Saat membandingkan raster multi-band, plugin menghitung skor GOF keseluruhan yang mencakup seluruh band.

5. **Eksekusi & Hasil**
   Klik tombol **Calculate** untuk memulai proses. Setelah selesai, skor **GOF (Goodness-of-Fit)** keseluruhan akan ditampilkan pada panel *Preview*, dan hasil secara mendetail per-band akan tersedia pada tabel hasil. Anda juga dapat menyimpannya ke fail CSV dengan tombol **Save CSV**.

## Instalasi plugin dari kode sumber

Plugin ini *open source*. Anda dapat mengedit dan mendistribusikan ini tetapi harus mencitasi aplikasi *plugin* ini dan Mapcurve (Hargrove et al. 2006) jika anda mengembangkan ini untuk mengembangkan *plugin* yang lain. PyQGIS dan OSGeoW *environment* harus terintegrasi pada IDE yang anda gunakan jika anda ingin menggunakan, mengembangkan, atau *build* dari kode sumber. Berikut beberapa perintah untuk mengintegrasikan dari Command Prompt di Windows.


```

    @echo off
    path %PATH%;%QGIS_PATH%\bin
    path %PATH%;%QGIS_PATH%\apps\grass\grass-78\lib
    path %PATH%;%QGIS_PATH%\apps\Qt5\bin
    path %PATH%;%QGIS_PATH%\apps\Python36\Scripts

    set PYTHONPATH=%PYTHONPATH%;%QGIS_PATH%\apps\qgis\python
    set PYTHONHOME=%QGIS_PATH%\apps\Python37  

    start "VisualStudioCode for QGIS" /B  "%VISUAL_STUDIO_CODE_PATH%\code.exe" %YOUR_PLUGIN_REPOSITORY% %*

```


Berikut beberapa perintah untuk mengompilasi plugin

```

    @echo off
    call "%QGIS_PATH%\bin\o4w_env.bat"
    call "%QGIS_PATH%\qt5_env.bat"
    call "%QGIS_PATH%\py3_env.bat"
    call "%OSGeo4W64_PATH%\bin\o4w_env.bat"
    call "%OSGeo4W64_PATH%\bin\qt5_env.bat"
    call "%OSGeo4W64_PATH%\bin\py3_env.bat"
    call "%OSGeo4W64_PATH%\bin\gdal-dev-env.bat"
    call "%OSGeo4W64_PATH%\bin\gdal-dev-py3-env.bat"
    call "%OSGeo4W64_PATH%\bin\proj-dev-env.bat"

    @echo on
    pyrcc5 -o resources.py resources.qrc

```

Anda dapat memmasang plugin dengan menyalin fail repositorinya ke folder plugin-plugin QGIS berada atau anda dapat memasangnya dengan perintah `pb_tool build`. Plugin baru tersebut dapat dioperasikan dengan merestart QGIS terlebih dahulu atau menggunakan plugin eksternal yaitu Plugin Reloader. Plugin Reloader tersedia di QGIS Plugin Repository (lihat https://plugins.qgis.org/plugins/plugin_reloader/).