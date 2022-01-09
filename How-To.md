## Firmware Patch

See [Bugs](../issues?q=is%3Aopen+is%3Aissue+label%3Abug) for a list of known issues.

Clone the repo, including submodules:

    git clone --recursive https://github.com/bangcorrupt/hacktribe.git
    cd hacktribe


Download Electribe 2 Sampler firmware version 2.02 and move `SYSTEM.VSB` to `hacktribe` directory.

Apply patch to Electribe Sampler firmware version 2.02 only:

    sha256sum -c hash/SYSTEM.VSB.sha
    bspatch SYSTEM.VSB hacked-SYSTEM.VSB patch/hacktribe-2.patch
    sha256sum -c hash/hacked-SYSTEM.VSB.sha

Make sure both checksums match, otherwise you get a brick.

You should see:

    SYSTEM.VSB: OK
    hacked-SYSTEM.VSB: OK
	

Edit header (only if installing on e2 synth):
    
    python scripts/e2-header.py hacked-SYSTEM.VSB

Set custom init pattern (optional):

    python scripts/e2s-init-pat.py hacked-SYSTEM.VSB your-init-pattern.e2spat


Move `hacked-SYSTEM.VSB` to SD card `System` directory and rename to `SYSTEM.VSB`.

Remove `e2sSample.all` from `Sample` directory, if present.

Follow the usual firmware update procedure and reboot.

Export all samples and reboot again.

Edit any existing e2sSample.all files to start at slot >=501 to prevent memory errors.

<br/>

## Factory Samples

Add factory samples from e2 sampler:

Install factory sampler firmware to sampler hardware (black or red).

Boot without an SD card.

Insert SD card and export all samples.

Use a computer to edit the e2sSample.all file so the first sample is in slot 501.

Install hacktribe, boot and import edited e2sSample.all.





