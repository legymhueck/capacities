# Maintainer: MicLeh <micleh at proton dot me>
_pkgname=capacities
_version=1.67.19
pkgname=${_pkgname}
pkgver=${_version}
pkgrel=1
pkgdesc="Personal Knowledge Management app - A studio for your mind"
arch=('x86_64' 'aarch64')
url="https://capacities.io/"
license=('custom')
provides=('capacities')
depends=('gtk3' 'nss' 'mesa' 'hicolor-icon-theme' 'zlib')
optdepends=(
  'libsecret: password/keyring integration'
  'gst-plugins-bad: multimedia playback support'
  'libnotify: desktop notifications'
)
conflicts=('capacities-appimage' 'capacities-bin')
options=('!strip' '!debug')

source=(
  "capacities-logo-black.png::https://capacities.io/word-logo-black.png"
)
source_x86_64=(
  "Capacities-${pkgver}.tar.gz::https://2vks4.upcloudobjects.com/capacities-desktop-app/Capacities-${pkgver}.tar.gz"
)
source_aarch64=(
  "Capacities-${pkgver}-arm64.tar.gz::https://2vks4.upcloudobjects.com/capacities-desktop-app/Capacities-${pkgver}-arm64.tar.gz"
)
sha256sums=('9df60bf4846adad4ea49f2c4ba6231141bd1454a62513017f5fe684c733c1bbf')
sha256sums_x86_64=('c74fced68384d22063a89cc21a9ec3432a8ba0412219c41b1c4203b88d5c24b1')
sha256sums_aarch64=('43122e1bd22311e6f05989dc92b28dce5aa7183152588d880e4f1ace9613d1f4')

package() {
  if [[ "${CARCH}" == "aarch64" ]]; then
    _srcdir="${srcdir}/Capacities-${pkgver}-arm64"
  else
    _srcdir="${srcdir}/Capacities-${pkgver}"
  fi

  install -dm755 "${pkgdir}/opt/${pkgname}"
  cp -a "${_srcdir}/." "${pkgdir}/opt/${pkgname}/"

  install -dm755 "${pkgdir}/usr/bin"
  ln -s "/opt/${pkgname}/capacities" "${pkgdir}/usr/bin/${pkgname}"

  install -dm755 "${pkgdir}/usr/share/applications"
  cat > "${pkgdir}/usr/share/applications/${pkgname}.desktop" << 'EOF'
[Desktop Entry]
Name=Capacities
Comment=Personal Knowledge Management app - A studio for your mind
Exec=/usr/bin/capacities %U
Icon=capacities
Terminal=false
Type=Application
Categories=Office;Utility;
StartupWMClass=Capacities
EOF

  install -dm755 "${pkgdir}/usr/share/icons/hicolor/256x256/apps"
  install -Dm644 "${srcdir}/capacities-logo-black.png" "${pkgdir}/usr/share/icons/hicolor/256x256/apps/capacities.png"

  install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"
  install -Dm644 "${_srcdir}/LICENSE.electron.txt" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.electron.txt"
  install -Dm644 "${_srcdir}/LICENSES.chromium.html" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSES.chromium.html"
}
