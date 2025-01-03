#### Can I buy hacktribe?

The patch will always be free (as in beer) and I can't distribute pre-patched firmware due to copyright.  

If you want to support the project financially you are very welcome to [become a sponsor](https://github.com/sponsors/bangcorrupt), 

see [How to support hacktribe](https://github.com/bangcorrupt/hacktribe/discussions/63) for more details. 

<br/>

#### Will hacktribe be updated?

Hacktribe will continue to be updated. Anything labeled enhancement is something I have some idea how to approach. 

Some of these may turn into features some day.

<br/>

#### When will there be a stable version?

This will always be a hack.  Each new feature is a bug.  

<br/>

#### How do I upgrade hacktribe?

Apply the latest patch to factory **sampler** firmware **2.02** every time. 

You can upgrade hacktribe without flashing back to factory firmware.  

Firmware update file must be at path `KORG/hacktribe/System/SYSTEM.VSB`.

There is no need to edit the file header if hacktribe or the sampler firmware is currently installed.

See [#281](../discussions/281).

<br/>

#### How can I restore the factory firmware?

Follow the [Hacktribe Tutorial](https://github.com/bangcorrupt/hacktribe-tutorial) to get the patched firmware files.

See [Revert to Factory Firmware](https://github.com/bangcorrupt/hacktribe/wiki/How-To#revert-to-factory-firmware) and [#70](../discussions/70), particularly [this comment](https://github.com/bangcorrupt/hacktribe/discussions/70#discussioncomment-6471355).

<br/>

#### Error, invalid file!

This usually means the file has the wrong device ID in the header.  

If you are installing Hacktribe from synth firmware you will need to edit the header to look like the synth firmware. 

    python e2-header.py SYSTEM.VSB synth


<br/>

#### Can you add X feature?

Probably not, but I might try. 

Small changes to existing features are much easier than big changes and new features.

<br/>

#### 8 Bar Patterns?

I haven't looked at longer patterns yet. 

It might be as simple as increasing the iterator and giving it more data to read, but I doubt it.

<br/>

#### How can I patch the firmware from a Windows OS?

Follow the [Hacktribe Tutorial](https://github.com/bangcorrupt/hacktribe-tutorial) to get the patched firmware files.

Alternatively, there is an GUI tool, but it is not maintained.

See [Patch with a GUI](https://github.com/bangcorrupt/hacktribe/wiki/How-To#patch-with-a-gui).

To patch manually try [bsdiff for Windows](https://www.pokorra.de/coding/bsdiff.html), which appears to provide bsdiff and bspatch executables.  I haven't tried these.

<br/>


#### How to apply the patch for a total noob?

Follow the [Hacktribe Tutorial](https://github.com/bangcorrupt/hacktribe-tutorial) to get the patched firmware files.

See [#41](../discussions/41).

<br/>


#### What the hash is a checksum?

Before patching the firmware, sha256 hash of SYSTEM.VSB should match the hash in `hash/SYSTEM.VSB.sha`. 

This proves you have the correct version of the factory firmware.

After patching the firmware, sha256 hash of hacked-SYSTEM.VSB should match the hash in `hash/hacked-SYSTEM.VSB.sha`. 

This proves you have the same modified firmware I have tested.

<br/>

#### Where are the factory samples?

See [Factory Samples](https://github.com/bangcorrupt/hacktribe/wiki/How-To#factory-samples) 

and [#77](https://github.com/bangcorrupt/hacktribe/discussions/77).

<br/>

#### Card format error

There were some bugs with card formatting when I changed the path from `KORG/electribe sampler` to `KORG/hacktribe`. 

See [#298](https://github.com/bangcorrupt/hacktribe/issues/298).

<br/>

#### I can't import my samples.

Edit the `e2sSample.all` file so the first sample is in slot 501.

Put the file at path `KORG/hacktribe/Sample/e2sSample.all`.

[How to edit e2sSample.all](https://github.com/bangcorrupt/hacktribe/discussions/73#discussioncomment-1961200)

<br/>

#### I can't export my samples.

Hacktribe will try to create files under the `KORG/hacktribe` directory.  

If this directory does not exist, many file operations will fail.

<br/>

#### The factory patterns sound wrong.

If you have the patterns from the sampler and the samples from the sampler, 

you can use [this script](https://github.com/bangcorrupt/hacktribe/blob/main/scripts/e2pat_shift.py) to edit the patterns.

See [this comment](https://github.com/bangcorrupt/hacktribe/discussions/61#discussioncomment-4502488).

<br/>

#### I think I found a bug.

Post a bug report in the [Issues](../issues) section.

<br/>

#### I have more questions.

Ask questions in the [Discussions](../discussions) section.

<br/>