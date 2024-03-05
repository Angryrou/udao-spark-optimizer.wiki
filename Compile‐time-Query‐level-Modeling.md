Show the most realistic setting.

### TPCH

```
python eval_model.py \
--benchmark tpch \
--ag_sign medium_quality \
--infer_limit 1e-5 \
--infer_limit_batch_size 10000 \
--ag_model_q_latency WeightedEnsemble_L2PO_Pareto4 \
--ag_model_q_io CatBoost
```


### TPCDS 

```python eval_model.py \
--benchmark tpch \
--ag_sign medium_quality \
--infer_limit 1e-5 \
--infer_limit_batch_size 10000 \
--ag_model_q_latency WeightedEnsemble_L2PO \
--ag_model_q_io CatBoost
```