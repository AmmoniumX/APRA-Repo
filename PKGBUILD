# Maintainer: Diego Garcia <diego.garcia.cr@gmail.com>
pkgname=hellocpp-git
pkgver=r2.91f69c3
pkgrel=1
pkgdesc="Simple C++ hello world example repo"
arch=('x86_64')
url="https://github.com/AmmoniumX/HelloWorld"
license=('unknown')
depends=('gcc-libs')
makedepends=('git' 'cmake' 'gcc')
provides=('hellocpp')
conflicts=('hellocpp')
source=("$pkgname::git+https://github.com/AmmoniumX/HelloWorld.git")
sha256sums=('SKIP')

pkgver() {
	cd "$pkgname"
	printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

build() {
	cmake -B build -S "$pkgname" \
		-DCMAKE_BUILD_TYPE=Release \
		-DCMAKE_INSTALL_PREFIX=/usr
	cmake --build build
}

package() {
	install -Dm755 build/hellocpp "$pkgdir/usr/bin/hellocpp"
	install -Dm644 "$pkgname/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
}
