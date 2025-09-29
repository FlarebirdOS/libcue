pkgname=libcue
pkgver=2.3.0
pkgrel=1
pkgdesc="Parses so-called cue sheets and handles the parsed data"
arch=('x86_64')
url="https://github.com/lipnitsk/libcue/"
license=(
    'GPL-2.0-only'
    'BSD-2-Clause'
)
depends=('glibc')
makedepends=('cmake')
source=(https://github.com/lipnitsk/libcue/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(cc1b3a65c60bd88b77a1ddd1574042d83cf7cc32b85fe9481c99613359eb7cfe)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
