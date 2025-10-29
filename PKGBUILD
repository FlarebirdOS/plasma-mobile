pkgname=plasma-mobile
pkgver=6.5.0
pkgrel=1
pkgdesc="Plasma Mobile shell components."
arch=('x86_64')
url="https://invent.kde.org/plasma/plasma-mobile"
license=('LGPL-2.0-or-later')
depends=(
    'kirigami-addons'
    'kpipewire'
    'kuserfeedback'
    'modemmanager-qt'
    'plasma-nm'
    'plasma-pa'
    'plasma-wayland-protocols'
    'powerdevil'
    'qqc2-breeze-style'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(21bf64edbbf944626e057dc22e922e816c5b55522e879eeb9cb610fd48583505)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
