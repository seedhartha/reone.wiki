## Requirements

- Python 3.8
- Audacity

## Setup

1. Follow setup instructions from https://github.com/NVIDIA/flowtron
2. Downgrade numba to 0.48: `pip install numba==0.48`
3. Install tensorboard: `pip install tensorboard`
4. Download [Flowtron LJS](https://drive.google.com/open?id=1Cjd6dK_eFz6DE0PKXKgKxrzTUqzzUDW-) model and place it under `flowtron/models`
5. Download [WaveGlow V4](https://drive.google.com/file/d/1okuUstGoBe_qZ4qUEF8CcwEugHP7GM_b/view) model and place it under `flowtron/models`
6. Apply [scripts/infer_from_model.patch](https://github.com/seedhartha/reone/blob/master/scripts/infer_from_model.patch) to Flowtron

## Training

**Note**: this will only work on Windows at the moment

1. Extract resources to a separate directory and convert TLK and DLG files to JSON using `scripts/extract.py`
2. Extract voice files of a particular NPC from streamwaves/streamvoice:

`@(Get-ChildItem -File -Recurse -Filter *bast*) | %{Copy-Item $_.fullname "D:/OpenKotOR/TTS/bastila"}` (PowerShell)

3. Unwrap voice files using reone-tools:

`@(Get-ChildItem -Filter *.wav) | %{&"reone-tools" --unwrap $_.name}`

4. Batch import unwrapped MP3 files into Audacity, resample to 22050 and export them as Signed 16-bit PCM WAV
5. Generate Flowtron filelists for a particular NPC using `scripts/filelists.py`: `python filelists.py bast`
6. Place generated filelists under `flowtron/filelists`
7. Edit `flowtron/config.json`:
    1. Set `train_config.batch_size` to a lower number depending on your GPU power
    2. Set `train_config.warmstart_checkpoint_path` to models/flowtron_ljs.pt
    3. Set `data_config.training_files` and `data_config.validation_files` to point to generated filelists
8. Begin training the model: `python train.py -c config.json -p train_config.ignore_layers=["speaker_embedding.weight"]`
9. Infer using the latest model snapshot: `python inference.py -c config.json -f outdir/model_2000 -w models/waveglow_256channels_universal_v4.pt -t "It is well know that deep generative models have a deep latent space!" -i 0`