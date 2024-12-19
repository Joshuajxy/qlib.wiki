* Create virtual environment

```
sudo apt install build-essential
conda init
source ~/.bashrc
```

* Clone the source code
```
git clone https://github.com/Joshuajxy/qlib.git
cd qlib
pip install e .
```

* Install dependency packages
```
# there is requirements.txt in each folder, you may need install it before run the script in the folder, such as
sudo apt-get install build-essential
pip install -r scripts/data_collector/yahoo/requirements.txt
```

* Install qlib 
```
# e means engineering mode, you can change the code and run it without building wheels 
pip install e .
```

* Fix conda init issue
```
# source /opt/conda/etc/profile.d/conda.sh
conda activate base

```

