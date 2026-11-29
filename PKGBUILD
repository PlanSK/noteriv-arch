pkgname=noteriv-git
pkgver=3.0.7.r278.ge91aa2b
pkgrel=1
pkgdesc="Modern Markdown editor with plugins, themes and Git/WebDAV sync"
arch=('x86_64')
url="https://github.com/thejacedev/Noteriv"
license=('MIT')

options=('!lto' '!debug')

depends=(
  'webkit2gtk-4.1'
  'gtk3'
  'libayatana-appindicator'
  'hicolor-icon-theme'
)

makedepends=(
  'git'
  'npm'
  'rust'
)
provides=('noteriv')
conflicts=('noteriv')

source=("Noteriv::git+https://github.com/thejacedev/Noteriv.git#branch=main")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/Noteriv"
  local version
  version=$(sed -n 's/^[[:space:]]*"version":[[:space:]]*"\([^"]*\)".*/\1/p' desktop/package.json | head -n1)
  printf '%s.r%s.g%s' "$version" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)" | tr '-' '_'
}

build() {
  cd "$srcdir/Noteriv/desktop"
  npm ci --no-audit --no-fund
  npm run build:next

  cd src-tauri
  cargo build --release --locked --features custom-protocol
}

package() {
  cd "$srcdir/Noteriv"

  install -Dm755 desktop/src-tauri/target/release/noteriv \
    "$pkgdir/usr/bin/noteriv"

  install -Dm644 desktop/src-tauri/icons/32x32.png \
    "$pkgdir/usr/share/icons/hicolor/32x32/apps/noteriv.png"
  install -Dm644 desktop/src-tauri/icons/128x128.png \
    "$pkgdir/usr/share/icons/hicolor/128x128/apps/noteriv.png"
  install -Dm644 desktop/src-tauri/icons/128x128@2x.png \
    "$pkgdir/usr/share/icons/hicolor/256x256/apps/noteriv.png"

  install -Dm644 LICENSE \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"

  install -Dm644 /dev/stdin "$pkgdir/usr/share/applications/noteriv.desktop" <<'EOF'
[Desktop Entry]
Name=Noteriv
Comment=Markdown editor
Exec=noteriv %U
Icon=noteriv
Terminal=false
Type=Application
Categories=Office;WordProcessor;TextEditor;
MimeType=x-scheme-handler/noteriv;text/markdown;
EOF
}
