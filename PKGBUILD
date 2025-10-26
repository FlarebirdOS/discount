pkgname=discount
pkgver=3.0.0d
pkgrel=1
pkgdesc="A Markdown implementation written in C"
arch=('x86_64')
url="https://www.pell.portland.or.us/~orc/Code/discount"
license=('BSD-3-Clause')
depends=('glibc')
source=(https://github.com/Orc/discount/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(0ed8cc27ac5d46dc6a8beedd5e5673ac8b466a6474bdb7d35f37c815f670385f)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --enable-all-features
        --with-fenced-code
        --shared
        --pkg-config
    )

    export CC="${CHOST}-gcc"
    export CXX="${CHOST}-g++"

    ./configure.sh "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    # fix ldconfig call
    sed -e 's|/sbin/ldconfig|/sbin/ldconfig -n|' -i librarian.sh

    make DESTDIR=${pkgdir} install
}
