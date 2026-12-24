# Maintainer: Marios Fakiolas <m.fakiolas@hotmail.gr>

pkgname=pq-doctor-bin
_pkgname=pq-doctor
pkgver=0.57.0
pkgrel=1
pkgdesc="Post-quantum readiness audit for hosts, endpoints, containers, Kubernetes and clouds"
arch=('x86_64' 'aarch64')
url="https://fakiolinho.github.io/pq-doctor/"
license=('MIT')
provides=("${_pkgname}=${pkgver}")
conflicts=("${_pkgname}")
options=('!strip')
source_x86_64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-x86_64-unknown-linux-musl.tar.gz")
sha256sums_x86_64=('bc7edb12ba365ebcedc03884a67f6d94c527b1a2d9c4195e3c2bc7dee10fbc9b')
source_aarch64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-aarch64-unknown-linux-musl.tar.gz")
sha256sums_aarch64=('70f223079b6fa17939df7257367f6506f7fe03b50a031dc666f5ea9673c9241c')

package() {
  install -Dm755 "${_pkgname}" "${pkgdir}/usr/bin/${_pkgname}"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 README.md "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 completions/pq-doctor.bash "${pkgdir}/usr/share/bash-completion/completions/${_pkgname}"
  install -Dm644 completions/pq-doctor.zsh "${pkgdir}/usr/share/zsh/site-functions/_${_pkgname}"
  install -Dm644 completions/pq-doctor.fish "${pkgdir}/usr/share/fish/vendor_completions.d/${_pkgname}.fish"
  install -Dm644 man/pq-doctor.1 "${pkgdir}/usr/share/man/man1/${_pkgname}.1"
}
