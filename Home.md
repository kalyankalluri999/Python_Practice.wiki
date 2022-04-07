Welcome to the Python_Practice wiki!

**Below is the python code for extracing zip files.**

_________________import zipfile_________________
_________________with zipfile.ZipFile('/content/drive/MyDrive/Newfolder/images.zip', 'r') as zip_ref:_________________
    _________________zip_ref.extractall('/content/drive/MyDrive/Project_ML/')_________________

**Below is the pthon code for extracting tar files.**

___________import tarfile___________
___________import os___________
___________path = r'/content/drive/MyDrive/Link_2'___________
___________os.chdir(path)___________
___________fname = os.listdir(".")[2]___________
___________fname___________
___________if fname.endswith("tar.gz"):___________
  ___________tar = tarfile.open(fname,"r:gz")___________
  ___________tar.extractall()___________
  ___________tar.close()___________
___________elif fname.endswith("tar"):___________
  ___________tar = tarfile.open(fname,"r:")___________
  ___________tar.extractall()___________
  ___________tar.close()___________

**Below is the code for loading mat files.**

_________a =  loadmat(r"/content/drive/MyDrive/Link_2/Train/train_data.mat")_________
_________print(a)_________

**Below is the piece of code for mounting google drive.**
_________from google.colab import drive_________
_________drive.mount('/content/drive')_________