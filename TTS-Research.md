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
5. Apply [scripts/infer_from_model.patch](https://github.com/seedhartha/reone/blob/master/scripts/infer_from_model.patch) while in Flowtron directory: `git apply infer_from_model.patch`
6. Set `model_config.n_speakers` in `config.json` to 2311 (number of speakers in LibriTTS)

## Inference

`python inference.py -c config.json -f MODEL_PATH -w models/waveglow_256channels_universal_v4.pt -t "TEXT_TO_INFER" -i SPEAKER_ID -s 0.5 -n 4000`

**Notes**:

- MODEL_PATH is a path to either a downloaded model (e.g., `models/flowtron_libritts2p3k.pt`), or the model you've trained (e.g., `outdir/model_10000`)
- SPEAKER_ID is a LibriTTS speaker ID from the table below
- File lists specified in `data_config` section of `flowtron/config.json` must contain the chosen speaker
- Argument `-s` sets speech variation - increase it to add expressiveness
- Argument `-n` sets the buffer size - increase it to infer longer texts
- Resulting WAV file will be saved under the `flowtron/results` directory

## Training

1. Prepare the data (KotOR):
    1. Extract resources to a separate directory and convert DLG and TLK files to JSON using [scripts/extract.py](https://github.com/seedhartha/reone/blob/master/scripts/extract.py)
    2. Generate Flowtron filelists for a particular speaker using [scripts/filelists.py](https://github.com/seedhartha/reone/blob/master/scripts/filelists.py): `python filelists.py SPEAKER [VORESREF]`, e.g. `python filelists.py bastila bast`
    3. Unwrap audio files based on generated filelists using [scripts/unwrap.py](https://github.com/seedhartha/reone/blob/master/scripts/unwrap.py): `python unwrap.py bastila_train_filelist.txt`
    4. Batch import unwrapped MP3 files into Audacity, resample to 22050 and export them as Signed 16-bit PCM WAV
    5. Place filelists under `flowtron/filelists` and edit them in any text editor:
        1. Update audio file paths to point to resampled audio files
        2. Change speaker ID (last column) to a matching LibriTTS speaker from the table below
2. Edit `flowtron/config.json`:
    1. Set `train_config.output_directory` to the directory in which to save trained models
    2. Set `train_config.batch_size` to a lower number depending on your GPU power
    3. Set `data_config.training_files` and `data_config.validation_files` to point to generated filelists
3. Fine-tune a model: `python train.py -c config.json -p train_config.finetune_layers=["speaker_embedding.weight"] train_config.warmstart_checkpoint_path="models/flowtron_libritts2p3k.pt"`

**Notes**:

- This guide is only for Windows users - Unix users are on their own
- When fine-tuning a LibriTTS model, validation loss plateaus at around 10,000 iterations

### Monitoring

It is a good idea to monitor your progress while training a model.

1. Run `tensorboard --logdir=outdir/logs` from the command line
2. Open http://localhost:6006 in a browser
3. Pay attention to the validation loss chart under the Scalars tab - it must be approaching -1. When it plateaus, you should probably stop training.

## LibriTTS Speakers

ID|Gender|Pitch
-|-|-
40|M|High
78|F|
83|M|Medium
87|F|
118|F|
125|F|
196|F|
200|M|Low
250|F|
254|M|Low

```
40 78 83 87 118 125 196 200 250 254 374 405 446 460 587 669 696 730 831 887 1069 1088 1116 1246 1263
 1502 1578 1841 1867 1963 1970 2092 2136 2182 2196 2289 2416 2436 2836 2843 2911 2952 3240 3242 3259
 3436 3486 3526 3664 3857 3879 3982 3983 4018 4051 4088 4160 4195 4267 4297 4362 4397 4406 4640 4680
 4788 5022 5104 5322 5339 5393 5652 5678 5703 5750 5808 6019 6064 6078 6081 6147 6181 6209 6272 6367
 6385 6415 6437 6454 6476 6529 6818 6836 6848 7059 7067 7078 7178 7190 7226 7278 7302 7367 7402 7447
 7505 7511 7794 7800 8051 8088 8098 8108 8123 8238 8312 8324 8419 8468 8609 8629 8770 8838
```