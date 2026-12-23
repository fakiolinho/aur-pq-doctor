# Maintainer: Marios Fakiolas <m.fakiolas@hotmail.gr>

pkgname=pq-doctor-bin
_pkgname=pq-doctor
pkgver=0.52.0
pkgrel=1
pkgdesc="Post-quantum readiness audit for hosts, endpoints, containers, Kubernetes and clouds"
arch=('x86_64' 'aarch64')
url="https://fakiolinho.github.io/pq-doctor/"
license=('MIT')
provides=("${_pkgname}=${pkgver}")
conflicts=("${_pkgname}")
options=('!strip')
source_x86_64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-x86_64-unknown-linux-musl.tar.gz")
sha256sums_x86_64=('0b9723036e59b7244371547eeacad134ac02c6c746ef57a47247eaa7132f4a86')
source_aarch64=("https://github.com/fakiolinho/pq-doctor/releases/download/v${pkgver}/pq-doctor-aarch64-unknown-linux-musl.tar.gz")
sha256sums_aarch64=('8b6f85fe4be66b37d6724f56d7224756a41dd85ddbf5ec56209862922d83734c')

package() {
  install -Dm755 "${_pkgname}" "${pkgdir}/usr/bin/${_pkgname}"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 README.md "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 completions/pq-doctor.bash "${pkgdir}/usr/share/bash-completion/completions/${_pkgname}"
  install -Dm644 completions/pq-doctor.zsh "${pkgdir}/usr/share/zsh/site-functions/_${_pkgname}"
  install -Dm644 completions/pq-doctor.fish "${pkgdir}/usr/share/fish/vendor_completions.d/${_pkgname}.fish"
  install -Dm644 man/pq-doctor.1 "${pkgdir}/usr/share/man/man1/${_pkgname}.1"
}
