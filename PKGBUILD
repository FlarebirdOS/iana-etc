pkgname=iana-etc
pkgver=20250926
pkgrel=2
pkgdesc="/etc/protocols and /etc/services provided by IANA"
arch=('x86_64')
url="https://www.iana.org/protocols"
license=('custom:none')
backup=(
    etc/protocols
    etc/services
)
source=(https://github.com/Mic92/iana-etc/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(61a54f38c69117f578ab7e7009e8c479475546368431ca135b1a4b735f63f939)

package() {
    cd ${pkgname}-${pkgver}

    install -vm644 services protocols -Dt ${pkgdir}/etc
}
