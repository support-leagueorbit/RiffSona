# AI engine setup

RiffSona's model is ACE-Step 1.5 turbo (MIT) with RiffSona's own adapter
(models/riffsona-d1 in this folder). Supported code revision:
ca1e85fe9430179831e6bc6be790c332190a3866. Model snapshot:
19671f406d603126926c1b7e2adc169acbcade22.

Upstream code: https://github.com/ace-step/ACE-Step-1.5
Model: https://huggingface.co/ACE-Step/Ace-Step1.5

Run "Set up RiffSona model" in this folder (or the one-line installer in the
README). It needs Python 3.12 and an NVIDIA GPU, and installs into
%ProgramData%/RiffSona/models/ace-step (shared by every Windows user of the PC): code/ at the pinned commit, weights/
checked file by file against Hugging Face's checksums, venv/ from a hash-locked
requirements file, and the adapter. silence_latent.pt is converted to
safetensors without unpickling; the player does not permit pickle loading.
Running it again resumes or repairs. To use a different folder, select it in
Settings and run Check GPU & readiness.

The optional engine has MIT code/model notices included under licenses/.
Do not call model weights public-domain instrument recordings.
