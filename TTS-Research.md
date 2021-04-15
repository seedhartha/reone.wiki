## Requirements

- NVIDIA GPU
- Python 3.8
- Audacity
- Git
- reone-tools (KotOR only)

## Setup

1. Follow setup instructions from https://github.com/NVIDIA/flowtron
2. Downgrade numba to 0.48: `pip install numba==0.48`
3. Install tensorboard: `pip install tensorboard`
4. Download pre-trained models and place them under `flowtron/models`:
    1. [Flowtron LJS](https://drive.google.com/file/d/1Cjd6dK_eFz6DE0PKXKgKxrzTUqzzUDW-/view)
    2. [Flowtron LibriTTS2K](https://drive.google.com/file/d/1sKTImKkU0Cmlhjc_OeUDLrOLIXvUPwnO/view)
    3. [WaveGlow V4](https://drive.google.com/file/d/1okuUstGoBe_qZ4qUEF8CcwEugHP7GM_b/view)
6. Apply [scripts/infer_from_model.patch](https://github.com/seedhartha/reone/blob/master/scripts/infer_from_model.patch) while in Flowtron directory: `git apply infer_from_model.patch`

## Inference

`python inference.py -c config.json -f MODEL_PATH -w models/waveglow_256channels_universal_v4.pt -t "It is well know that deep generative models have a deep latent space!" -i 0 -s 0.5`

**Notes**:

- MODEL_PATH is a path to either a downloaded model (e.g., `models/flowtron_ljs.pt`), or the model you've trained (e.g., `outdir/model_10000`)
- Sigma parameter (`-s`) controls speech variation
- Resulting WAV file will be saved under the `flowtron/results` directory

## Training

1. Prepare the data (KotOR):
    1. Extract resources to a separate directory and convert DLG and TLK files to JSON using [scripts/extract.py](https://github.com/seedhartha/reone/blob/master/scripts/extract.py)
    2. Generate Flowtron filelists for a particular speaker using [scripts/filelists.py](https://github.com/seedhartha/reone/blob/master/scripts/filelists.py): `python filelists.py SPEAKER [VORESREF]`, e.g. `python filelists.py bastila bast`
    3. Unwrap audio files based on generated filelists using [scripts/unwrap.py](https://github.com/seedhartha/reone/blob/master/scripts/unwrap.py): `python unwrap.py bastila_train_filelist.txt`
    4. Batch import unwrapped MP3 files into Audacity, resample to 22050 and export them as Signed 16-bit PCM WAV
    5. Place filelists under `flowtron/filelists`, open them in any text editor and update audio file paths to point to resampled audio files
2. Edit `flowtron/config.json`:
    1. Set `train_config.output_directory` to the directory in which to save trained models
    2. Set `train_config.batch_size` to a lower number depending on your GPU power
    3. Set `data_config.training_files` and `data_config.validation_files` to point to generated filelists
3. Train or fine-tune a model:
    1. Fine-tuning (works best with female voices): `python train.py -c config.json -p train_config.finetune_layers=["speaker_embedding.weight"] train_config.warmstart_checkpoint_path="models/flowtron_libritts2p3k.pt"`
    2. Training (much slower, untested): `python train.py -c config.json -p train_config.ignore_layers=["speaker_embedding.weight"] train_config.warmstart_checkpoint_path="models/flowtron_ljs.pt"`

### Monitoring

It is a good idea to monitor your progress while training a model.

1. Run `tensorboard --logdir=outdir/logs` from the command line
2. Open http://localhost:6006 in a browser
3. Pay attention to the validation loss chart under the Scalars tab - it must be approaching -1. When it plateaus or goes in a different direction, you should probably stop training.

**Notes**:

- This guide is only for Windows users - Unix users are on their own
- When fine-tuning, expect to run for at least 10k iterations, before you get first results - that is given your dataset is good enough