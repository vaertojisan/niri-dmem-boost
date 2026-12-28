# Maintainer: vart <vaertojisan@proton.me>
pkgname=niri-dmem-boost
pkgver=0.1.0
pkgrel=1
pkgdesc='Keep dmem.low raised on the cgroup of the focused niri window'
arch=('any')
url='https://github.com/vaertojisan/niri-dmem-boost'
license=('GPL-3.0-only')
depends=(
  'niri'
  'dmemcg-booster'
  'python'
  'libx11'
  'libxres'
  'systemd'
  'xdotool'
)
install=niri-dmem-boost.install
source=()
sha256sums=()

package() {
  install -Dm755 "$startdir/local/bin/niri-dmem-boost" "$pkgdir/usr/bin/niri-dmem-boost"
  install -Dm644 "$startdir/config/systemd/user/niri-dmem-boost.service" \
    "$pkgdir/usr/lib/systemd/user/niri-dmem-boost.service"
  # Package install uses /usr/bin instead of ~/.local/bin.
  sed -i 's|%h/.local/bin/niri-dmem-boost|/usr/bin/niri-dmem-boost|' \
    "$pkgdir/usr/lib/systemd/user/niri-dmem-boost.service"
}
