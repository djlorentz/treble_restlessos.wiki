# Notes

I really like this project as the unofficial spin of Graphene, works out of the
box and is well put together.

There are some improvements over the standard TrebleDroid build, namely around
the inclusion of a debug build with su and adb enabled and a release build that
more closely matches the Android security model.

## changes

The following relates to the author cawilliamson's personal patches that differ
from the normal TrebleDroid patches.

One change in the RestlessOS patches is to use quad9 as the DNS resolver and
reachability tests (9.9.9.9 and 2620:fe::fe).

Same with the NTP servers the change is from Google's ntp://time.android.com
to the standard NTP pool server ntp://pool.ntp.org.

In the captive portal check, that is the check to see if the wifi connection
requires additional authentication (think hotel wifi), the test URL is changed
from Google's "http://connectivitycheck.gstatic.com/generate_204" to the 
GrapheneOS "http://connectivitycheck.grapheneos.network/generate_204".

The certificate transparency check has been changed from the google URL
"https://www.gstatic.com/android/certificate_transparency/" to the developer's
own site "https://gstatic-ct.chrisaw.io/".

There are also a suite of release patches that re-secure TrebleDroid.

## bootstrapping

To use this project locally I have made a some scripts copied from the
project's github yaml scripts.

The bootstrap script gets all of the source required to build the GSI,
this should be usable with curl | sh.

The project private signing key is not available so we have commented out the
following line from the downloaded manifest in ```.repo/local_manifests/default.xml```.

```xml
  <!-- vendor-priv -->
  <project path="vendor/cawilliamson-priv" name="vendor_cawilliamson-priv" remote="cawilliamson-priv" revision="main" clone-depth="1" />
```

## building

There are some issues building this on a current Linux installation as the build
requires the Java 17 development environment. It is possible to "cheat" and use
Android Studio to build the app outside of the main build process, the only
requirement is that the file ```src/treble_app/TrebleApp.apk exists.

Once the TrebleApp.apk is available the build script can be run

```sh
scritps/build.sh
```

The GSI output can be found at

```
src/out/target/product/tdgsi_arm64_ab/obj/PACKAGING/target_files_intermediates/treble_arm64_bvN-target_files/IMAGES/system.img
```

