pkgname=iana-etc
pkgver=20250807
pkgrel=1
pkgdesc="/etc/protocols and /etc/services provided by IANA"
arch=('x86_64')
url="https://www.iana.org/protocols"
license=('custom:none')
backup=(etc/protocols
    etc/services)
source=(https://github.com/Mic92/iana-etc/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(4f88470a2cac2a2f9568285aaff9aeaee0ab66c6ba3c12bba51adca915fa92b1)

package() {
    cd ${pkgname}-${pkgver}

    install -vm644 services protocols -Dt ${pkgdir}/etc
}
