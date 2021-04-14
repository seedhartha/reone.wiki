## Setup

- Install Python 3.8
- Follow setup instructions from https://github.com/NVIDIA/flowtron
- Downgrade numba to 0.48: `pip install numba==0.48`
- Install tensorboard: `pip install tensorboard`
- Download [Flowtron LJS](https://drive.google.com/open?id=1Cjd6dK_eFz6DE0PKXKgKxrzTUqzzUDW-) model and place it under flowtron/models
- Download [WaveGlow V4](https://drive.google.com/file/d/1okuUstGoBe_qZ4qUEF8CcwEugHP7GM_b/view) model and place it under flowtron/models
- Open `inference.py` in any text editor end replace all occurences of `origin='bottom'` with `origin='lower'`

## Training

- Extract resources to a separate directory using `scripts/extract.py`.
- Extract all NPC audio files from streamwaves/streamvoice:

`@(Get-ChildItem -File -Recurse -Filter *bast*) | %{Copy-Item $_.fullname "D:/OpenKotOR/TTS/bastila"}` (PowerShell)

