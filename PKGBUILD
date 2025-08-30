pkgname=libseccomp
pkgver=2.6.0
pkgrel=1
pkgdesc="Enhanced seccomp library"
arch=('x86_64')
url="https://github.com/seccomp/libseccomp"
license=('LGPL-2.1-only')
depends=('glibc')
makedepends=('gperf')
source=(https://github.com/seccomp/libseccomp/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(83b6085232d1588c379dc9b9cae47bb37407cf262e6e74993c61ba72d2a784dc)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

