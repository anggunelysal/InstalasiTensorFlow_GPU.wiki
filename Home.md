# Instalasi TensorFlow GPU


Halloow. Dah siap buat instalasi TensorFlow GPU ? Kuy laaah…
Sebelum masuk ke proses instalasi TensorFlow GPU, kita pastikan dahulu bahwa sistem kita memenuhi beberapa persyaratan berikut :

* Nvidia GPU (GTX 650 or newer)
* CUDA Toolkit v9.0
* CuDNN v7.0.5
* Anaconda with Python 3.7 (Optional)


**Install dan download CUDA v9.0 Toolkit dengan [klik disini](https://developer.nvidia.com/cuda-90-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork)** 

**Install CUDNN :**
* Go to https://developer.nvidia.com/rdp/cudnn-download
* Create a user profile if needed and log in
* Select cuDNN v7.0.5 (Feb 28, 2018), for CUDA 9.0
* Download cuDNN v7.0.5 Library for Windows 10
* Extract the contents of the zip file (i.e. the folder named cuda) inside `<INSTALL_PATH>\NVIDIA GPU Computing Toolkit\CUDA\v9.0\`, dimana `<INSTALL_PATH>` terinstal pada lokasi default `<INSTALL_PATH> = C:\Program Files`.

**Pengaturan Environment :**
* Klik start dan search " environment variables"
* Klik tombol Environment variables
* Klik pada Path system variable dan pilih edit
Tambahkan path berikut : 

`> <INSTALL_PATH>\NVIDIA GPU Computing Toolkit\CUDA\v9.0\bin`

`> <INSTALL_PATH>\NVIDIA GPU Computing Toolkit\CUDA\v9.0\libnvvp`

`> <INSTALL_PATH>\NVIDIA GPU Computing Toolkit\CUDA\v9.0\extras\CUPTI\libx64`

`> <INSTALL_PATH>\NVIDIA GPU Computing Toolkit\CUDA\v9.0\cuda\bin`

**Buat Virtual Environment baru dengan Conda**
* Buka Anaconda/Command Prompt baru.
* Type command berikut:
> conda create -n tensorflow_gpu pip python=3.6
* Maka akan terbentu virtual environment baru dengan namatensorflow_gpu
* Kemudian kita aktifkan virtual environment tensorflow_gpu dengan menjalankan anaconda prompt :
> activate tensorflow_gpu
* Ketika kita sudah mengaktifkan virtual environment, maka cmd path kita akan jadi seperti ini:
> (tensorflow_gpu) C:\Users\Dell>

***

**Install TensorFlow GPU Pada Python** 
* Buka Anaconda/Command Prompt baru dan aktifkan environment tensorflow_gpu 
* Kemudian type berikut pada command line:
> pip install --ignore-installed --upgrade tensorflow-gpu==1.9
* Tunggu proses instalasi sampai selesai.

**Test Instalasi** 
* Buka Anaconda/Command Prompt baru dan aktifkan environment tensorflow_gpu
* Start sesi interpreter python baru dengan menjalankan:
> python
* Ketika interpreter terbuka, type :

`>>> import tensorflow as tf`

Kemudian jalankan code berikut :

`>>> hello = tf.constant('Hello, TensorFlow!')`

`>>> sess = tf.Session()`

* Untuk mengetahui bahwa proses instalasi TensorFlow berhasil, maka jalankan kode berikut :

`>>> print(sess.run(hello))`

Ketika outputnya sebagai berikut : 

`b'Hello, TensorFlow!'!'`
Maka instalasi **selesai**