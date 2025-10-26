pkgname=vulkan-headers
pkgver=1.4.328.1
pkgrel=2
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
    'git'
    'ninja'
    'python'
)
source=(git+ssh://git@github.com/KhronosGroup/Vulkan-Headers#tag=vulkan-sdk-${pkgver}
    0001-Remove-Werror.patch)
sha256sums=(e41b9597581e451bdd879d3286fc30ff4cfc84685042398cda0b646f6aa370de
    9ff43b3b4d7c5311ff1e846d60d9029788881a049c205332bd523b84b624fb3d)

prepare() {
    cd Vulkan-Headers

    # GCC 15 fix
    git apply -3 ${srcdir}/0001-Remove-Werror.patch
}

build() {
    cd Vulkan-Headers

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
    cd Vulkan-Headers

    DESTDIR=${pkgdir} cmake --install flarebird-build

    python3 -m compileall -d /usr ${pkgdir}/usr
    python3 -O -m compileall -d /usr ${pkgdir}/usr
}
