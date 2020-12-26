# gccgo backport to 8.3.0

Changes were filtered to the following paths:
* `gcc/go/Make-lang.in`
* `gcc/go/config-lang.in`
* `gcc/go/gccgo.texi`
* `gcc/go/go-backend.c`
* `gcc/go/go-c.h`
* `gcc/go/go-gcc-diagnostics.cc`
* `gcc/go/go-gcc.cc`
* `gcc/go/go-gcc.h`
* `gcc/go/go-lang.c`
* `gcc/go/go-linemap.cc`
* `gcc/go/go-location.h`
* `gcc/go/go-sha1.cc`
* `gcc/go/go-system.h`
* `gcc/go/gospec.c`
* `gcc/go/lang-specs.h`
* `gcc/go/lang.opt`
* `gcc/godump.c`
* `gcc/testsuite/gcc.misc-tests/godump*`
* `gcc/testsuite/go.*/`
* `gcc/testsuite/lib/go*.exp`
* `gotools/`
* `libffi/testsuite/libffi.go/`

Then `gcc/go/gofrontend/` and `libgo/` were grafted on top of that.

## Original commit list
Comparing [`releases/gcc-8.3.0`](https://github.com/gcc-mirror/gcc/releases/tag/releases%2Fgcc-8.3.0) to `master` ([`168be2b3afddd41d4575ed55439231812bc3e7c9`](https://github.com/gcc-mirror/gcc/commit/168be2b3afddd41d4575ed55439231812bc3e7c9)).
* [`cceec1556eea9b83f494104ceb70a11ea20cb481`](https://github.com/gcc-mirror/gcc/commit/cceec1556eea9b83f494104ceb70a11ea20cb481)
* [`2f55f4aa6c403c58480cc9040b1c17238c17a54f`](https://github.com/gcc-mirror/gcc/commit/2f55f4aa6c403c58480cc9040b1c17238c17a54f)
* [`88f1232807e44dbf4e74bf7976c424c0c0a5c355`](https://github.com/gcc-mirror/gcc/commit/88f1232807e44dbf4e74bf7976c424c0c0a5c355)
* [`a0e8e6308fa856a7783f4c60938f0c57521cb473`](https://github.com/gcc-mirror/gcc/commit/a0e8e6308fa856a7783f4c60938f0c57521cb473)
* [`00abf86c47606f8220d6508654ef52ef11d76e3d`](https://github.com/gcc-mirror/gcc/commit/00abf86c47606f8220d6508654ef52ef11d76e3d) **skipped**
* [`3d78e00879b42574c9b0084c30f1361f0cfb9101`](https://github.com/gcc-mirror/gcc/commit/3d78e00879b42574c9b0084c30f1361f0cfb9101) **skipped**
* [`0b7fb27b698da38fd13108ecc914613f85f66f9d`](https://github.com/gcc-mirror/gcc/commit/0b7fb27b698da38fd13108ecc914613f85f66f9d) **skipped**
* [`dd931d9b48647e898dc80927c532ae93cc09e192`](https://github.com/gcc-mirror/gcc/commit/dd931d9b48647e898dc80927c532ae93cc09e192)
* [`5433e40109e4d846c93a156160ec08edba34fed1`](https://github.com/gcc-mirror/gcc/commit/5433e40109e4d846c93a156160ec08edba34fed1) **skipped**
* [`19071aa48cc07a78b0ccbafd8f3e8df61607be06`](https://github.com/gcc-mirror/gcc/commit/19071aa48cc07a78b0ccbafd8f3e8df61607be06)
* [`033eb5671769a4c681a44aad08a454e667e08502`](https://github.com/gcc-mirror/gcc/commit/033eb5671769a4c681a44aad08a454e667e08502) **skipped**
* [`943cc2fb6463ab8e06c2f2bcc4281a65e9dc4a78`](https://github.com/gcc-mirror/gcc/commit/943cc2fb6463ab8e06c2f2bcc4281a65e9dc4a78)
* [`a4e30bef6446858bba7222afcf233c2d92e5c774`](https://github.com/gcc-mirror/gcc/commit/a4e30bef6446858bba7222afcf233c2d92e5c774)
* [`22e052725189a472e4e86ebb6595278a49f4bcdd`](https://github.com/gcc-mirror/gcc/commit/22e052725189a472e4e86ebb6595278a49f4bcdd) **skipped**
* [`964f78b7e75a4dd4c5c68cec0858270fbfc1d37b`](https://github.com/gcc-mirror/gcc/commit/964f78b7e75a4dd4c5c68cec0858270fbfc1d37b)
* [`620e594be58d2f933902a6619fd20aa618070b4b`](https://github.com/gcc-mirror/gcc/commit/620e594be58d2f933902a6619fd20aa618070b4b) **skipped**
* [`862ec76377acf7a20009d755f45d8480868c3fc8`](https://github.com/gcc-mirror/gcc/commit/862ec76377acf7a20009d755f45d8480868c3fc8)
* [`3f27508ce4fa615a96f9a2e1bfa3c431879ac6ae`](https://github.com/gcc-mirror/gcc/commit/3f27508ce4fa615a96f9a2e1bfa3c431879ac6ae) **skipped**
* [`a5544970246db337977bb8b69ab120e9ef209317`](https://github.com/gcc-mirror/gcc/commit/a5544970246db337977bb8b69ab120e9ef209317) **skipped**
* [`67914693144c02e0be2e6356d9162e775fb4971d`](https://github.com/gcc-mirror/gcc/commit/67914693144c02e0be2e6356d9162e775fb4971d) **skipped**
* [`eea11d66bcc0a549fa95f71a7a6bfb97a8dbc7e1`](https://github.com/gcc-mirror/gcc/commit/eea11d66bcc0a549fa95f71a7a6bfb97a8dbc7e1)
* [`5686a6b7a67691dcbe5bd669f826f5ce09dd9fc2`](https://github.com/gcc-mirror/gcc/commit/5686a6b7a67691dcbe5bd669f826f5ce09dd9fc2)
* [`4f4a855d82a889cebcfca150a7a43909bcb6a346`](https://github.com/gcc-mirror/gcc/commit/4f4a855d82a889cebcfca150a7a43909bcb6a346)
* [`2c5b39203276b00496ef32468ccb61d445aef97b`](https://github.com/gcc-mirror/gcc/commit/2c5b39203276b00496ef32468ccb61d445aef97b)
* [`ce4321c918aa0d17ecd7da6c3deb43524b1729cf`](https://github.com/gcc-mirror/gcc/commit/ce4321c918aa0d17ecd7da6c3deb43524b1729cf)
* [`7ca1909caa2d7ba833b4ecb424cf5b50180f42d5`](https://github.com/gcc-mirror/gcc/commit/7ca1909caa2d7ba833b4ecb424cf5b50180f42d5)
* [`0ce1c30b22af976b99a1183213ff070ea206d2c9`](https://github.com/gcc-mirror/gcc/commit/0ce1c30b22af976b99a1183213ff070ea206d2c9)
* [`b90fff0cc04c63d7cf23d689dbf1bc91f799de2c`](https://github.com/gcc-mirror/gcc/commit/b90fff0cc04c63d7cf23d689dbf1bc91f799de2c)
* [`fba70f605e759144eeebfaabcf12756906578d59`](https://github.com/gcc-mirror/gcc/commit/fba70f605e759144eeebfaabcf12756906578d59)
* [`2bf2aa34d132ced67908cbde5819c3bbbc0d6b3f`](https://github.com/gcc-mirror/gcc/commit/2bf2aa34d132ced67908cbde5819c3bbbc0d6b3f)
* [`c0017f91c4895e8cc625614454d0e2571c077770`](https://github.com/gcc-mirror/gcc/commit/c0017f91c4895e8cc625614454d0e2571c077770)
* [`c1d9a8f5904a22f2e1e8ec8f52a9dde30c560809`](https://github.com/gcc-mirror/gcc/commit/c1d9a8f5904a22f2e1e8ec8f52a9dde30c560809)
* [`f837b9c41a6ca8be317a762410fb7811b3fddde6`](https://github.com/gcc-mirror/gcc/commit/f837b9c41a6ca8be317a762410fb7811b3fddde6)
* [`fbe4e644c0c8f1303ec91a25b8da6e626976500c`](https://github.com/gcc-mirror/gcc/commit/fbe4e644c0c8f1303ec91a25b8da6e626976500c)
* [`395389bf9492a69db79747943d32abd0b7ac36c3`](https://github.com/gcc-mirror/gcc/commit/395389bf9492a69db79747943d32abd0b7ac36c3)
* [`5c7247b7b7ad2ad27bec55bb39c3064fe32452f0`](https://github.com/gcc-mirror/gcc/commit/5c7247b7b7ad2ad27bec55bb39c3064fe32452f0)
* [`00a0e1f5a3bd62519e4742477e11a32c7df2db98`](https://github.com/gcc-mirror/gcc/commit/00a0e1f5a3bd62519e4742477e11a32c7df2db98)
* [`d54cf3a449fad57fcad8d2eafb8bb3d49585ea65`](https://github.com/gcc-mirror/gcc/commit/d54cf3a449fad57fcad8d2eafb8bb3d49585ea65)
* [`e2790e1eab7bfaae5a733ed742a59a518253a645`](https://github.com/gcc-mirror/gcc/commit/e2790e1eab7bfaae5a733ed742a59a518253a645)
* [`6c1dae73cd2ceb6a326f786f6d4e8674863de45e`](https://github.com/gcc-mirror/gcc/commit/6c1dae73cd2ceb6a326f786f6d4e8674863de45e) **skipped**
* [`99b1c316ec974a39bdd949f8559bb28861b69592`](https://github.com/gcc-mirror/gcc/commit/99b1c316ec974a39bdd949f8559bb28861b69592) **skipped**
* [`df375b0321f9a5360fd04435ee5832c253aa4175`](https://github.com/gcc-mirror/gcc/commit/df375b0321f9a5360fd04435ee5832c253aa4175) **skipped**
* [`f44526e367a99b8699fbdc31bb9bcc0618dbe072`](https://github.com/gcc-mirror/gcc/commit/f44526e367a99b8699fbdc31bb9bcc0618dbe072)
* [`aa8901e9bb0399d2c16f988ba2fe46eb0c0c5d13`](https://github.com/gcc-mirror/gcc/commit/aa8901e9bb0399d2c16f988ba2fe46eb0c0c5d13)
* [`6ed760441a35e308dc434fac1f6a6589668ee928`](https://github.com/gcc-mirror/gcc/commit/6ed760441a35e308dc434fac1f6a6589668ee928) **skipped**
* [`7e7065b976573cb392d435856a5f9e5a6424a57c`](https://github.com/gcc-mirror/gcc/commit/7e7065b976573cb392d435856a5f9e5a6424a57c) **skipped**
* [`8d9254fc8aa32619f640efb01cfe87cc6cdc9ce1`](https://github.com/gcc-mirror/gcc/commit/8d9254fc8aa32619f640efb01cfe87cc6cdc9ce1) **skipped**
* [`5a8ea165926cb0737ab03bc48c18dc5198ab5305`](https://github.com/gcc-mirror/gcc/commit/5a8ea165926cb0737ab03bc48c18dc5198ab5305)
* [`eef00439e6723e089e74cd374474e0eac0a9f513`](https://github.com/gcc-mirror/gcc/commit/eef00439e6723e089e74cd374474e0eac0a9f513)
* [`6e6e3f144a33ae504149dc992453b4f6dea12fdb`](https://github.com/gcc-mirror/gcc/commit/6e6e3f144a33ae504149dc992453b4f6dea12fdb) **skipped**
* [`f4b9b136808c31118c52c0addafb3fd323484d1b`](https://github.com/gcc-mirror/gcc/commit/f4b9b136808c31118c52c0addafb3fd323484d1b)
* [`ba948b37768c99cd8eb9f5b6fbd45fcf4bd15b78`](https://github.com/gcc-mirror/gcc/commit/ba948b37768c99cd8eb9f5b6fbd45fcf4bd15b78) **skipped**
* [`0cdde1e7ae197366e17e5ef50bf68d4d5760df01`](https://github.com/gcc-mirror/gcc/commit/0cdde1e7ae197366e17e5ef50bf68d4d5760df01)
* [`4f0606fe4bbf1346f83dd4d0c9060c6b46672a7d`](https://github.com/gcc-mirror/gcc/commit/4f0606fe4bbf1346f83dd4d0c9060c6b46672a7d) **skipped**
* [`9a02d31baa5e83387b3bbfaadca70f4ebc6cce15`](https://github.com/gcc-mirror/gcc/commit/9a02d31baa5e83387b3bbfaadca70f4ebc6cce15)
* [`ba6498124c35e60360f9492d7b5651d0f486d110`](https://github.com/gcc-mirror/gcc/commit/ba6498124c35e60360f9492d7b5651d0f486d110) **skipped**
* [`693a79a355e13b3cf381d4adebe3fcea2736c8f0`](https://github.com/gcc-mirror/gcc/commit/693a79a355e13b3cf381d4adebe3fcea2736c8f0)
* [`d326ebc94f3b2b0d962fb9e253564b39106a10da`](https://github.com/gcc-mirror/gcc/commit/d326ebc94f3b2b0d962fb9e253564b39106a10da) **skipped**
* [`a774a6a2fbeaf7cbcb7a7afe433418f2d740b45b`](https://github.com/gcc-mirror/gcc/commit/a774a6a2fbeaf7cbcb7a7afe433418f2d740b45b) **skipped**
* [`73cf5da233b4cd0f140dd997270e88de63e27db7`](https://github.com/gcc-mirror/gcc/commit/73cf5da233b4cd0f140dd997270e88de63e27db7)
* [`0df5fa66b668795d65cdc45c8a5c8969fd56d1b9`](https://github.com/gcc-mirror/gcc/commit/0df5fa66b668795d65cdc45c8a5c8969fd56d1b9)
* [`03ea48ff27fd40b04b148f7006a02513a887ad0d`](https://github.com/gcc-mirror/gcc/commit/03ea48ff27fd40b04b148f7006a02513a887ad0d)
* [`30b76d90596178c3a71910104326c12a4a2ac25f`](https://github.com/gcc-mirror/gcc/commit/30b76d90596178c3a71910104326c12a4a2ac25f)

## Results

[Final commit list](https://github.com/sroracle/gcc/compare/releases%2Fgcc-8.3.0...gccgo-backport). This includes the following fixup commits:

* [`f7eb59de2d51be6bee673dd62b18ea393da8ee2b`](https://github.com/sroracle/gcc/commit/f7eb59de2d51be6bee673dd62b18ea393da8ee2b)
* [`582d254928c153553eb81303eefb1e5316d7355a`](https://github.com/sroracle/gcc/commit/582d254928c153553eb81303eefb1e5316d7355a)
* [`a60808cb90e515fc228400a9e3d3377a17b0fa09`](https://github.com/sroracle/gcc/commit/a60808cb90e515fc228400a9e3d3377a17b0fa09)

`gcc/go/gofrontend/` and `libgo/` were updated in the following commits:

* [`0ce47c59468350c201d05c8997c81d2ce046a500`](https://github.com/sroracle/gcc/commit/0ce47c59468350c201d05c8997c81d2ce046a500)

[Compare the latest pull with gcc trunk.](https://github.com/sroracle/gcc/compare/master...gcc-mirror:master)