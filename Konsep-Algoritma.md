Plugin ini mempunyai tiga konsep metode yaitu *MapCurve*, *Squential*, *Nearest Neighbour*, and *Wilkersat*. Metode *MapCurve* digunakan untuk menghitung tingkat kesamaan peta. Metode lainnya digunakan untuk pencarian dua fitur peta yang cocok untuk dihitung kesamaannya pada sebuah layer. Pengguna dapat menentukan batas ambang kesamaan peta untuk memastikan peta tersebut sama dengan asumsi mereka.

## Mapcurves (Hargrove et al. 2006)

Algoritma *MapCurve* digunakan untuk memeriksa kesamaan peta pata dua peta yang berbeda. Algoritma *MapCurve* dikembangkan oleh Hagrove et al. (2006). Algoritma tersebut dapat mengkalkulasi proporsi kesamaan peta. Algoritma tersebut dapat diterapkan pada peta berbasis vektor.

<div align="center">
<img src="https://latex.codecogs.com/svg.latex?GOF_{Mapcurves}=\sum{\frac{C}{C+A}\times\frac{C}{C+B}}"/>
<img src="(uploads/79e0483a7fa9a4ce311b13898bb876fa/image.png"/>
</div>

## Squential

Metode Squential akan mengecek semua fitur di layer yang berada di dalam *bounding box* geometri tiap fitur tersebut.

<div align="center">
<img src="uploads/f9e09081a97f5ea91bea66e8fb0c3272/image.png"/>
</div>

## Nearest Neighbor

Metode Nearest Neighbour akan mengecek fitur-fitur pada layer dengan kotak yang ditentukan. Kotak akan dibuat dalam radius yang ditentukan sendiri oleh pengguna.

<div align="center">
<img src="uploads/d6d582d10f4e7c4832191dd9cd4eaccb/image.png"/>
</div>

Geometri yang akan diperiksa akan digeser ke titik tengah pasangannya sebelum menghitung skor kesamaannya.

## Wilkerstat

Metode Wilkerstat bergantung pada stuktur data pada sistem basis data BPS. Metode tersebut mencocokkan *primary keys* pada isian attribut setiap fitur pada layer. Atribut tersebut adalah PROVNO, KABKOTNO, KECNO, dan DESANO. (lihat https://sig.bps.go.id/)
