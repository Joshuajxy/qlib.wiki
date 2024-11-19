* Get China Data from Source
```
# get 1d data
python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/cn_data --region cn

# get 1min data
python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/cn_data_1min --region cn --interval 1min

```

* Get US Data from Source
```
# get 1d data
python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/us_data --region us

# get 1min data
python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/us_data_1min --region us --interval 1min

```
* * above data are from qlib server the data is not latest

* Access the data
```python
from pprint import pprint

instruments = ["sh600519"]
fields = [
    "P($$roewa_q)",
    "P(Ref($$roewa_q, 1))",
    "P($$yyonli_q)",
    "$close",
    "P($$roewa_q) * $close"
]

# Mao Tai published 2019Q2 report at 2019-07-13 & 2019-07-18
# Reference: http://www.cninfo.com.cn/new/commonUrl/pageOfSearch?url=disclosure/list/search&lastPage=index
data = D.features(instruments, fields, start_time="2019-01-01", end_time="2019-07-19", freq="day")
pprint(data)
```

* Update data
```
python scripts/data_collector/yahoo/collector.py update_data_to_bin --qlib_data_1d_dir <user data dir> --trading_date <start date> --end_date <end date>
# Update China Data
python scripts/data_collector/yahoo/collector.py update_data_to_bin --region CN --qlib_data_1d_dir ~/.qlib/qlib_data/cn_data/ --trading_date 2010-01-01 --end_date 2024-11-15
# Update US Data
python scripts/data_collector/yahoo/collector.py update_data_to_bin --region US --qlib_data_1d_dir ~/.qlib/qlib_data/us_data/ --trading_date 2010-01-01 --end_date 2024-11-15

```