Show the most realistic setting.

### TPCH
For good performance with fast inference time. lat_wmape=12.0%, io_wmape=2.7%, Taking ~0.1s to evaluate test set.

```bash
python eval_model.py \
--benchmark tpch \
--ag_sign medium_quality \
--infer_limit 1e-5 \
--infer_limit_batch_size 10000 \
--ag_model_q_latency WeightedEnsemble_L2PO_Pareto4 \
--ag_model_q_io CatBoost
```


### TPCDS 

For good performance with fast inference time. lat_wmape=15.5%, io_wmape=2.8%, Taking ~0.11s to evaluate test set.
```bash 
python eval_model.py \
--benchmark tpcds \
--ag_sign medium_quality \
--infer_limit 1e-5 \
--infer_limit_batch_size 10000 \
--ag_model_q_latency WeightedEnsemble_L2PO \
--ag_model_q_io CatBoost
```