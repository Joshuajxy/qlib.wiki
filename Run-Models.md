* Run models
```
# run all models
python run_all_model.py run
# run one model
python run_all_model.py run --models=tra
```

* If no space issue happens
```
# remove all temp env
rm -rf /tmp/tmp*
```

# run selected models with sp500
```
python run_all_model_us.py run 3 lightgbm Alpha158 sp500
python run_all_model_us.py run --models=[alstm,adarnn,add] Alpha158 sp500


# skip some models which has issues
# models failed: mlp
# models verified: adarnn, add, catboost, doubleensemble, gats, gru,
python run_all_model_us.py run 1 --models=[adarnn, add, catboost, doubleensemble, gats, gru, mlp] --exclude=True