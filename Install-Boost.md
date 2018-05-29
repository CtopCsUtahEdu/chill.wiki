# Install Boost for Rose

## Supported version

Rose only support version of boost from 1.51 - 1.61 except 1.54, as listed in `ROSE/config/support-boost.m4`. Using later versions for compilation is also possible but need to add the specific version to the exception list prior to building Rose.

## Steps

If we want to install boost to `BOOSTHOME`:

* download and unzip boost source, recommend using a version that rose support. Going into the boost source.
* `./bootstrap.sh --prefix=BOOSTHOME --with-libraries=chrono,date_time,filesystem,iostreams,program_options,random,regex,signals,system,thread,wave`
* `./b2  --prefix=BOOSTHOME -sNO_BZIP2=1 install`