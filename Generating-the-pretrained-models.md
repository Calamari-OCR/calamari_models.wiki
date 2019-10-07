# Antiqua modern
Used dataset:
* UW3
```
LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64 PYTHONPATH=$PWD python3 -u calamari_ocr/scripts/cross_fold_train.py \
--run 'srun -p ls6 --gres=gpu:1' \
--files /scratch/Datensets_Bildverarbeitung/OCR/uw3/train/uw3-lines/book/\*/\*.dew.png \
--max_iters 1000000 --num_threads 10 --display 1000 \
--best_models_dir ~/calamari_models/antiqua_modern \
--batch_size 5 \
--checkpoint_frequency 0 \
--train_data_on_the_fly --validation_data_on_the_fly --no_auto_compute_codec --whitelist_files calamari_ocr/test/data/uw3_50lines/full_codec.txt
```
The parameters
```
--train_data_on_the_fly --validation_data_on_the_fly --no_auto_compute_codec --whitelist_files calamari_ocr/test/data/uw3_50lines/full_codec.txt
```
are optional