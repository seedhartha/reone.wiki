## Requirements

- Python 3.8
- Audacity

## Setup

- Follow setup instructions from https://github.com/NVIDIA/flowtron
- Downgrade numba to 0.48: `pip install numba==0.48`
- Install tensorboard: `pip install tensorboard`
- Download [Flowtron LJS](https://drive.google.com/open?id=1Cjd6dK_eFz6DE0PKXKgKxrzTUqzzUDW-) model and place it under flowtron/models
- Download [WaveGlow V4](https://drive.google.com/file/d/1okuUstGoBe_qZ4qUEF8CcwEugHP7GM_b/view) model and place it under flowtron/models
- Open `inference.py` in any text editor end replace all occurences of `origin='bottom'` with `origin='lower'`

## Training

**Note**: this will only work on Windows at the moment

- Extract resources to a separate directory and convert TLK and DLG files to JSON using `scripts/extract.py`
- Extract voice files of a particular NPC from streamwaves/streamvoice:

`@(Get-ChildItem -File -Recurse -Filter *bast*) | %{Copy-Item $_.fullname "D:/OpenKotOR/TTS/bastila"}` (PowerShell)

- Unwrap voice files using reone-tools:

`@(Get-ChildItem -Filter *.wav) | %{&"reone-tools" --unwrap $_.name}`

- Batch import unwrapped MP3 files into Audacity, resample to 22050 and export them as Signed 16-bit PCM WAV
- Generate Flowtron filelists for a particular NPC using `scripts/filelists.py`: `python filelists.py bast`
- Place generate filelists under flowtron/filelists
- Edit flowtron/config.json:
    - Change `train_config.batch_size` to a lower number depending on your GPU