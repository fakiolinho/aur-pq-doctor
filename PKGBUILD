# Maintainer: Marios Fakiolas <m.fakiolas@hotmail.gr>

pkgname=pq-doctor-bin
_pkgname=pq-doctor
pkgver=0.61.0
pkgrel=1
pkgdesc="Post-quantum readiness audit for hosts, endpoints, containers, Kubernetes and clouds"
arch=('x86_64' 'aarch64')
url="https://fakiolinho.github.io/pq-doctor/"
license=('MIT')
provides=("${_pkgname}=${pkgver}")
conflicts=("${_pkgname}")
options=('!strip')
source_x86_64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-x86_64-unknown-linux-musl.tar.gz")
sha256sums_x86_64=('6b2c651f9c307881a3adb493b2a04aedabc561700ee80518704cd03aaa6196b5')
source_aarch64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-aarch64-unknown-linux-musl.tar.gz")
sha256sums_aarch64=('c787446b1bbe119b8a47c5d031c2a3313632c1dce071d38df01ef4a9ce34b724')

package() {
  install -Dm755 "${_pkgname}" "${pkgdir}/usr/bin/${_pkgname}"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 README.md "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 completions/pq-doctor.bash "${pkgdir}/usr/share/bash-completion/completions/${_pkgname}"
  install -Dm644 completions/pq-doctor.zsh "${pkgdir}/usr/share/zsh/site-functions/_${_pkgname}"
  install -Dm644 completions/pq-doctor.fish "${pkgdir}/usr/share/fish/vendor_completions.d/${_pkgname}.fish"
  install -Dm644 man/pq-doctor.1 "${pkgdir}/usr/share/man/man1/${_pkgname}.1"
}
