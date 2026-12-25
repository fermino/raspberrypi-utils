# Maintainer: Fermín Olaiz <fermin@olaiz.net>

pkgname=raspberrypi-utils
_commit=0042bc493d71c86f15c502c3cf34a1e2bab62842
pkgver=20261222
pkgrel=1
pkgdesc='Scripts and simple applications for the Raspberry Pi'
arch=(aarch64 armv7h x86_64)
url='https://github.com/raspberrypi/utils'
license=(BSD-3-Clause)
depends=(
    dtc         # libfdt, kdtc
    glibc
    gnutls
    ncurses     # rpi-gpu-usage
    perl        # kdtc
    python      # dtapply, otamaker, otpset, overlaycheck, ovmerge, splash-assembler
    sh
)
makedepends=(cmake)
optdepends=(
    'gcc: C preprocessor for kdtc and overlaycheck'
    'git: kernel tree detection in kdtc and overlaycheck, ovmerge -b'
    'openssl: signing in otamaker'
    'usbutils: USB devices in raspinfo'
)
_src="utils-$_commit"
source=(
    "$pkgname-${_commit::10}.tar.gz::$url/archive/$_commit.tar.gz"
    raspberrypi-utils-private-files.patch
    60-raspberrypi-utils.rules
)
sha256sums=('18c104af522e64251b9c72623d34a0a1926ed67537c7e4a9414bd130dbdbb9d9'
            'b4bf1e97cb02b7627d6cadcc1065f69c3af853b7c47cdeea8b71479c7b244fea'
            '35902b4c29ca9a3d1ba2f76066aaf177c3377026910ecac05c855909ea04f40c')

prepare() {
    cd "$_src"

    # Make ovmerge and overlaycheck look for their private files outside /usr/bin
    patch -Np1 --fuzz=0 -i "$srcdir/raspberrypi-utils-private-files.patch"
}

build() {
    # Discard the CMake cache so that GnuTLS is checked again on every run
    cmake --fresh -B build -S "$_src" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=None \
        -DBUILD_SHARED_LIBS=ON \
        -DPIOLIB_VERSION="$pkgver"
    cmake --build build
}

package() {
    DESTDIR="$pkgdir" cmake --install build

    # rpi-fw-crypto is only built when CMake finds GnuTLS
    if [[ ! -x $pkgdir/usr/bin/rpi-fw-crypto ]]; then
        echo "package: rpi-fw-crypto was not built, is gnutls installed?" >&2
        return 1
    fi

    # Private files of ovmerge and overlaycheck out of /usr/bin
    install -d "$pkgdir/usr/lib/$pkgname" "$pkgdir/usr/share/$pkgname"
    mv "$pkgdir/usr/bin/ovmerge_engine.py" "$pkgdir/usr/lib/$pkgname/"
    chmod 644 "$pkgdir/usr/lib/$pkgname/ovmerge_engine.py"
    mv "$pkgdir/usr/bin/overlaycheck_exclusions.txt" "$pkgdir/usr/share/$pkgname/"

    # Package the bytecode, otherwise running it as root writes an unowned __pycache__
    python -m compileall -q -o 0 -o 1 -s "$pkgdir" -p / "$pkgdir/usr/lib/$pkgname/ovmerge_engine.py"

    # vcgencmd and rpi-fw-crypto for the video group, see the rules file
    install -Dm644 -t "$pkgdir/usr/lib/udev/rules.d" "$srcdir/60-raspberrypi-utils.rules"

    install -Dm644 "$_src/LICENCE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
