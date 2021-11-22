## How To

Clone the repo, including submodules:

    git clone --recursive https://github.com/bangcorrupt/hacktribe.git
    cd hacktribe


Download Electribe Sampler firmware version 2.02 and move `SYSTEM.VSB` to `hacktribe` directory

Apply patch to Electribe Sampler firmware version 2.02 only:

    sha256sum -c hash/SYSTEM.VSB.sha
    bspatch SYSTEM.VSB hacked-SYSTEM.VSB patch/hacktribe-2.patch
    sha256sum -c hash/hacked-SYSTEM.VSB.sha


Edit header if currently running synth firmware:
    
    python scripts/e2-header.py hacked-SYSTEM.VSB

Set custom init pattern (optional):

    python scripts/e2s-init-pat.py hacked-SYSTEM.VSB your-init-pat.e2spat


Move `hacked-SYSTEM.VSB` to SD card `System` directory and rename to `SYSTEM.VSB`.

Follow the usual firmware update procedure.

Use `samples/hacktribe-blank-e2sSample.all` to free up sampling time.

See [Bugs](../../issues?q=is%3Aopen+is%3Aissue+label%3Abug) for a list of known issues.
