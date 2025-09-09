pkgname=xorg-xcmsdb
pkgver=1.0.7
pkgrel=1
pkgdesc="Device Color Characterization utility for X Color Management System"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT-open-group')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(5ec4068e488187b05ea92ee1362c96b78a90f19ccc7a1844c5921d70626bbc38)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
