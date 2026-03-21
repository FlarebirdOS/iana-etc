pkgname=iana-etc
pkgver=20260310
pkgrel=4
pkgdesc="/etc/protocols and /etc/services provided by IANA"
arch=('x86_64')
url="https://www.iana.org/protocols"
license=('custom:none')
backup=(
    etc/protocols
    etc/services
)
source=(https://github.com/Mic92/iana-etc/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(b4cec480429eaf02885b3c313c94eae9135ae89588064f300d6865e6f4c49d86)

package() {
    cd ${pkgname}-${pkgver}

    install -vm644 services protocols -Dt ${pkgdir}/etc
}
