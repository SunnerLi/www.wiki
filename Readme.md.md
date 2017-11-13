LSUN Dataset Wrapper
---

This folder collects the script with new python version(3+). The original version is [here](https://github.com/fyu/lsun). I merge `download.py` which is written by [dalematt](https://github.com/fyu/lsun/issues/5). The generated images will locate in `../data/lsun/` folder.    

Usage
---
#### Download data
Please make sure you have cURL installed
```bash
# Download the whole latest data set
python2.7 download.py
# Download the whole latest data set to <data_dir>
python2.7 download.py -o <data_dir>
# Download data for bedroom
python2.7 download.py -c bedroom
# Download testing set
python2.7 download.py -c test
```