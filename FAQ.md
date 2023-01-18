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

<br/>

#### How can I restore the factory firmware?

For sampler, just install the factory firmware.  

For synth, edit the header of factory `SYSTEM.VSB` to look like sampler firmware, then install.

Firmware update file must be at path `KORG/hacktribe/System/SYSTEM.VSB`.  

See [#70](../discussions/70).

<br/>

#### Error, invalid file!

That error message usually means the file has the wrong device ID in the header.  

If you are installing Hacktribe from synth firmware you will need to edit the header to look like the sampler firmware. 

    python e2-header.py SYSTEM.VSB sampler

The synth only see files under the `KORG/electribe` directory, 

check the hacked SYSTEM.VSB is at the correct location: `KORG/electribe/System/SYSTEM.VSB`.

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

I don't know a lot about Windows. 

I found [bsdiff for Windows](https://www.pokorra.de/coding/bsdiff.html) which appears to provide bsdiff and bspatch executables.  I haven't tried these.

<br/>


#### How to apply the patch for a total noob?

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

#### I can't import my samples.

Edit the `e2sSample.all` file so the first sample is in slot 501.

Put the file at path `KORG/hacktribe/Sample/e2sSample.all`.

[How to edit e2sSample.all](https://github.com/bangcorrupt/hacktribe/discussions/73#discussioncomment-1961200)

<br/>

#### I can't export my samples.

Hacktribe will try to create files under the `KORG/hacktribe` directory.  

If this directory does not exist, many file operations will fail.

<br/>

#### I think I found a bug.

Post a bug report in the [Issues](../issues) section.

<br/>

#### I have more questions.

Ask questions in the [Discussions](../discussions) section.

<br/>