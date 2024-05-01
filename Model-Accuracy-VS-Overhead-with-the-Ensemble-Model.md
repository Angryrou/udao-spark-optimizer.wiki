We train `high_quality` and `medium_quality` models with AutoGluon with different time limitations.

```bash
# under playground

bm=tpch
quality=high_quality
for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
  python train_ensemble_models_time_measure.py --hp_choice tuned-0215 --q_type q_compile \
  --ag_sign $quality --benchmark $bm --ag_time_limit $tl
done

bm=tpch
quality=medium_quality
for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
  python train_ensemble_models_time_measure.py --hp_choice tuned-0215 --q_type q_compile \
  --ag_sign $quality --benchmark $bm --ag_time_limit $tl
done

bm=tpcds
quality=high_quality
for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
  python train_ensemble_models_time_measure.py --hp_choice tuned-0215 --q_type q_compile \
  --ag_sign $quality --benchmark $bm --ag_time_limit $tl
done

bm=tpcds
quality=medium_quality
for tl in 60 120 300 600 900 1800 3600 7200 10800 21600; do
  python train_ensemble_models_time_measure.py --hp_choice tuned-0215 --q_type q_compile \
  --ag_sign $quality --benchmark $bm --ag_time_limit $tl
done
```