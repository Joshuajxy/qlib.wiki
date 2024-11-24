* Create virtual environment
```
python3.8 -m venv py38
source py38/bin/activate

conda create -n py37 python=3.7 -y

```

* Clone the source code
```
git clone https://github.com/Joshuajxy/qlib.git
cd qlib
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
#fix the issue KeyError: 'CONDA_PREFIX'
```
source ~/.bashrc
```
