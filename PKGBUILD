# Maintainer: Ayush Kumar Gupta <gt-ayush@outlook.com>
pkgname=blackarts-dark-theme
pkgver=$(date +"%Y%m%d")
pkgrel=1
pkgdesc="Blackarts dark theme"
arch=('any')
url="https://github.com/gt-ayush/blackarts-dark-theme"
license=('GPL3')
source=()
sha256sums=('SKIP')

package() {
    cd "$srcdir"
    install -dm755 "${pkgdir}/usr/share/themes"
    cp -r usr/share/themes/* "${pkgdir}/usr/share/themes/"
}
