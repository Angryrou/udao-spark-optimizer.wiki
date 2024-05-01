We train `high_quality` and `medium_quality` models with AutoGluon with different time limitations.

```bash
# under playground

for bm in tpch tpcds; do
  for quality in medium_quality high_quality; do
    for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
      python train_ensemble_models_time_measure.py --hp_choice tuned-0215 --q_type q_compile \
      --ag_sign $quality --benchmark $bm --ag_time_limit $tl
    done
  done
done

for bm in tpch tpcds; do
  for quality in high_quality medium_quality; do
    for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
      python eval_ensemble_models.py --hp_choice tuned-0215 --q_type q_compile \
      --ag_sign $quality --benchmark $bm --ag_time_limit $tl \
      --ag_model_q_latency WeightedEnsemble_L3 \
      --ag_model_q_io CatBoost \
      --new_recording
    done
  done
done
```