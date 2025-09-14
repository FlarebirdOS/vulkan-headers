pkgname=vulkan-headers
pkgver=1.4.326
pkgrel=1
pkgdesc="Vulkan header files"
arch=('x86_64')
url="https://www.khronos.org/vulkan"
license=(
    'Apache-2.0'
    'MIT'
)
groups=('vulkan-devel')
makedepends=(
    'cmake'
    'ninja'
    'python'
)
source=(https://github.com/KhronosGroup/Vulkan-Headers/archive/v${pkgver}/Vulkan-Headers-${pkgver}.tar.gz)
sha256sums=(19eed9a3f1e96f7fa2a30317f99374103589fba5766f9743ab61265c6889c099)

build() {
    cd Vulkan-Headers-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_SYSCONFDIR=/etc
        -D CMAKE_SKIP_INSTALL_RPATH=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd Vulkan-Headers-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    python3 -m compileall -d /usr ${pkgdir}/usr
    python3 -O -m compileall -d /usr ${pkgdir}/usr
}
