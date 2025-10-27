pkgname=python-rich
pkgver=14.2.0
pkgrel=1
pkgdesc="Render rich text, tables, progress bars, syntax highlighting, markdown and more to the terminal"
arch=('x86_64')
url="https://github.com/willmcgugan/rich"
license=('MIT')
depends=(
    'python-markdown-it-py'
    'python-pygments'

)
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
    'python-poetry-core'
)
source=(https://github.com/willmcgugan/rich/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(589ddd6a66adbffb9d0e406da9d529a886d2c040177da4b72fad4a8563ff5afc)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
