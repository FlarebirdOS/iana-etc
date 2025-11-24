pkgname=iana-etc
pkgver=20251022
pkgrel=3
pkgdesc="/etc/protocols and /etc/services provided by IANA"
arch=('x86_64')
url="https://www.iana.org/protocols"
license=('custom:none')
backup=(
    etc/protocols
    etc/services
)
source=(https://github.com/Mic92/iana-etc/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(4b944a355b326941a9ffb4461c98a746f148ec320449e919400467f8598c5479)

package() {
    cd ${pkgname}-${pkgver}

    install -vm644 services protocols -Dt ${pkgdir}/etc
}
