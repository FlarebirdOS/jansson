pkgname=jansson
pkgver=2.14.1
pkgrel=1
pkgdesc="C library for encoding, decoding and manipulating JSON data"
arch=('x86_64')
url="https://www.digip.org/jansson"
license=('MIT')
depends=('glibc')
source=(https://github.com/akheron/jansson/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(6bd82d3043dadbcd58daaf903d974891128d22aab7dada5d399cb39094af49ce)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    CFLAGS+=' -ffat-lto-objects' ./configure ${configure_args[@]}

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
