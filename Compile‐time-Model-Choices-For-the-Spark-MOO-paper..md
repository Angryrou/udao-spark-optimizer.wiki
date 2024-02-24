Here is the summary of the model choices for compile-time optimization.

At the compile time, we will have two options of models: 

1. the `subQ-compile` model, aiming at the logical query plan corresponding to the query stage, using the estimated estimations only available at compile time.
2. the `subQ-runtime` model, aiming at the logical query plan corresponding to the query stage, using the runtime metrics. 

Here are some sample code in terms of how to use them in both TPCH and TPCDS

## Ensembled Models

Here is a list of examples running compile_time_hierarchical_optimizer.py with recommended model choices. The time evaluation is tested on an idle CPU node - node20 with 32 cores. I do not run it on GPU because it is not idle, and we will expect a small time improvement when running on an idle GPU node.

### TPCH

- subQ-compile: we got lat-WMAPE: 0.134, io-WAMPE=0.027, ~100ms for 14K theta choices in one call (xput in the test set: 70K/s)
	```bash
	model1=WeightedEnsemble_L2_FULL
	model2=CatBoost
	python compile_time_hierarchical_optimizer.py \
	--q_type qs_lqp_compile \
	--ag_model_qs_ana_latency $model1 \
	--ag_model_qs_io $model2 \
	--graph_choice gtn \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \
	--ag_time_limit 21600 \
	--ag_sign "high_quality" \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \ 
        --clf_recall_xhold -1 # set to -1 to enable all trained classifiers
	```

- subQ-runtime: we got lat-WMAPE: 0.110, io-WMAPE: 0.0007, 6-8s for 14K theta choices in one call on node 20. We also have an internal debug choice at this [PR42](https://github.com/Angryrou/udao-spark-optimizer/pull/42) (xput in the test set: 2.3K/s)
	```bash
	model1=WeightedEnsemble_L3PO_Pareto15
	model2=ExtraTreesMSE
	python compile_time_hierarchical_optimizer.py \
	--q_type qs_lqp_runtime \
	--ag_model_qs_ana_latency $model1 \
	--ag_model_qs_io $model2 \
	--graph_choice gtn \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \
	--ag_time_limit 10800 \
	--ag_sign "high_quality" \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \ 
        --clf_recall_xhold -1 # set to -1 to enable all trained classifiers
	```

### TPCDS


- subQ-compile: lat-WMAEP: 0.249, io-WMAPE: 0.098, 60K/s
	```bash
	model1=WeightedEnsemble_L3_FULL
	model2=CatBoost
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpcds \
	--q_type qs_lqp_compile \
	--ag_model_qs_ana_latency $model1 \
	--ag_model_qs_io $model2 \
	--graph_choice gtn \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \
	--ag_time_limit 10800 \
	--ag_sign "high_quality" \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
        --clf_recall_xhold -1 # set to -1 to enable all trained classifiers
	```

- subQ-runtime: lat-WMAPE: 0.216, io-WMAPE: 0.024, 1.4K/s
	```bash
	model1=WeightedEnsemble_L3PO_Pareto22
	model2=RandomForestMSE
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpcds \
	--q_type qs_lqp_runtime \
	--ag_model_qs_ana_latency $model1 \
	--ag_model_qs_io $model2 \
	--graph_choice gtn \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \
	--ag_time_limit 10800 \
	--ag_sign "high_quality" \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
        --clf_recall_xhold -1 # set to -1 to enable all trained classifiers
	```


## GTN+MLP
### TPCH: 

- subQ-compile
	```bash
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpch \
	--q_type qs_lqp_compile \
	--graph_choice gtn \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
	--use_mlp
	```

- subQ-runtime
	```bash
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpch \
	--q_type qs_lqp_runtime \
	--graph_choice gtn \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
	--use_mlp
	```

### TPCDS:

- subQ-compile
	```bash
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpcds \
	--q_type qs_lqp_compile \
	--graph_choice gtn \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \
	--use_mlp
	```	

- subQ-runtime
	```bash
	python compile_time_hierarchical_optimizer.py \
	--benchmark tpcds \
	--q_type qs_lqp_runtime \
	--graph_choice gtn \
	--moo_algo "div_and_conq_moo%B" \
	--n_c_samples 128 \
	--n_p_samples 128 \
	--infer_limit 1e-5 \
	--infer_limit_batch_size 10000 \	
	--use_mlp
	```
	