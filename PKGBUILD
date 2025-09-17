pkgname=speex
pkgver=1.2.1
pkgrel=1
pkgdesc="A free codec for free speech"
arch=('x86_64')
url="https://www.speex.org"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'libogg'
    'speexdsp'
)
source=(https://downloads.xiph.org/releases/speex/${pkgname}-${pkgver}.tar.gz)
sha256sums=(4b44d4f2b38a370a2d98a78329fefc56a0cf93d1c1be70029217baae6628feea)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
