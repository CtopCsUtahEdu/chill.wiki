# Install Rose

Installing Rose following the [guide](http://rosecompiler.org/ROSE_HTML_Reference/installation.html) from [official documentation](http://rosecompiler.org/ROSE_HTML_Reference/index.html)

The following is a simplified walkthrough of the specific command used.

## Steps

The following steps will try to install Rose into `ROSEHOME`

* Follow the [link above](http://rosecompiler.org/ROSE_HTML_Reference/installation.html) to install the dependencies, including [Boost](install-boost).
* Configure Rose
  * clone the source and go into the directory. Let's call it `ROSESRC`
  * `./build`
  * you may need to change `config/support-boost.m4` to allow your boost version(>1.61): see appendix
  * make an out-of-tree build directory. Let's call it `ROSEBUILD`
  * `cd ROSEBUILD; ROSESRC/configure --prefix=ROSEHOME --enable-languages=c,c++ --with-boost=BOOSTHOME --without-java`
* Build rose:
  * add where boost stores its shared library to `LD_LIBARARY_PATH`, which should be `BOOSTHOME/lib`
  * In ROSEBUILD type: `make`
  * Several problems are to be expected due to different Rose version or system's version of gcc, etc.
    * EDG binary problem: follow the [guide](http://rosecompiler.org/ROSE_HTML_Reference/group__installing__edg.html) or see appendix
* Install: `make install`


## Appendix 

### Using an unsupported boost version: 

```
diff --git a/config/support-boost.m4 b/config/support-boost.m4
index 025bf2c446..dab978ef7f 100644
--- a/config/support-boost.m4
+++ b/config/support-boost.m4
@@ -130,6 +130,7 @@ AM_CONDITIONAL(ROSE_USING_BOOST_VERSION_GE_1_59, test $rose_boost_version -ge 10
 AM_CONDITIONAL(ROSE_USING_BOOST_VERSION_GE_1_60, test $rose_boost_version -ge 106000)
 AM_CONDITIONAL(ROSE_USING_BOOST_VERSION_GE_1_61, test $rose_boost_version -ge 106100)
 AM_CONDITIONAL(ROSE_USING_BOOST_VERSION_GE_1_62, test $rose_boost_version -ge 106200)
+AM_CONDITIONAL(ROSE_USING_BOOST_VERSION_GE_1_63, test $rose_boost_version -ge 106300)
 
 # DQ (10/22/2015): Added acceptable case 1.54.
 # DQ (8/2/2016): Added acceptable case 1.55 through 1.61.
@@ -145,6 +146,7 @@ if test \
    -o "x$rose_boost_version" = "x105800" -o "x$_version" = "x1.58" \
    -o "x$rose_boost_version" = "x105900" -o "x$_version" = "x1.59" \
    -o "x$rose_boost_version" = "x106000" -o "x$_version" = "x1.60" \
+   -o "x$rose_boost_version" = "x106300" -o "x$_version" = "x1.63" \
    -o "x$rose_boost_version" = "x106100" -o "x$_version" = "x1.61"
 then
     echo "Reasonable version of Boost found!"
```

### EDG problem: using an unsupported version of gcc

#### Method 1(official)

Choose the binary with the same tag on this [website](http://www.rosecompiler.org/edg_binaries/) for the closest version of gcc that you have. For example:

If rose is trying to download http://www.rosecompiler.org/edg_binaries/roseBinaryEDG-4-9-x86_64-pc-linux-gnu-gnu-6.3-4.`<tag>`.tar.gz

And obviously it will fail because there is no binary for gcc 6.3. But, I've found that 6.1 is a supported version, then I'll do:

```
wget http://www.rosecompiler.org/edg_binaries/roseBinaryEDG-4-9-x86_64-pc-linux-gnu-gnu-6.1-4.<tag>.tar.gz
```
And follow the same instructions on the [website](http://rosecompiler.org/ROSE_HTML_Reference/group__installing__edg.html)

#### Method 2(unofficial)

When `make`, add `FRONTEND_CXX_VENDOR_AND_VERSION2=gnu-x.x` to the command.

For example, if I'm on gcc-7.2 and the most recently supported version is 6.1, I'll add:

`make <other...> FRONTEND_CXX_VENDOR_AND_VERSION2=gnu-6.1`