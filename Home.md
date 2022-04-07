Welcome to the Python_Practice wiki!

# **Below is the python code for extracing zip files.**

`import zipfile`


`with zipfile.ZipFile('/content/drive/MyDrive/Newfolder/images.zip', 'r') as zip_ref:`


`zip_ref.extractall('/content/drive/MyDrive/Project_ML/')`

# **Below is the pthon code for extracting tar files.**

`import tarfile`

`import os`

`path = r'/content/drive/MyDrive/Link_2'`

`os.chdir(path)`

`fname = os.listdir(".")[2]`

`fname`

`if fname.endswith("tar.gz"):`

  `tar = tarfile.open(fname,"r:gz")`

  `tar.extractall()`

  `tar.close()`

`elif fname.endswith("tar"):`

  `tar = tarfile.open(fname,"r:")`

  `tar.extractall()`

  `tar.close()`


# **Below is the code for loading mat files.**

`a =  loadmat(r"/content/drive/MyDrive/Link_2/Train/train_data.mat")`

`print(a)`

# **Below is the piece of code for mounting google drive.**

`from google.colab import drive`

`drive.mount('/content/drive')`