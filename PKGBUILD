pkgname=rf-night-shutdown
pkgver=0.1.0
pkgrel=1
_commit='5edcb596c262dd8a865a4780f15ca07026ca62f6'
pkgdesc='Automated night shutdown policy (23:45-05:00) with systemd timers and warnings'
arch=('any')
url='https://github.com/robert-flo/aur-night-shutdown'
license=('MIT')
options=('!debug')
depends=('bash' 'systemd')
optdepends=('libnotify: notificaciones gráficas de aviso a 15 y 5 minutos')
source=(
  "${pkgname}-${_commit}.tar.gz::${url}/archive/${_commit}.tar.gz"
)
sha256sums=(
  'c185cf223daeee83d99bf82d6e91d490f13b87b2a14104ec8948f86e767297e4'
)

package() {
  local source_dir="${srcdir}/aur-night-shutdown-${_commit}"
  make -C "${source_dir}" DESTDIR="${pkgdir}" PREFIX=/usr install
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
