pkgname=mdadm
pkgver=4.4
pkgrel=1
pkgdesc="A tool for managing/monitoring Linux md device arrays, also known as Software RAID"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/utils/mdadm"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'systemd'
)
makedepends=(
    'git'
    'man-db'
)
backup=(etc/mdadm.conf)
source=(git+https://git.kernel.org/pub/scm/utils/mdadm/mdadm.git#tag=${pkgname}-${pkgver}
    mdadm.conf)
sha256sums=(b19d301ddb06a6f361819f60ddfc74c7562e4078dcadaaf06234cf5b65eba23a
    77d2cee69f9008318ddea60e253cd9416a3850e9e36d5bc55f51d9df4810544d)

prepare() {
    cd ${pkgname}

    # mdadm: add attribute nonstring for signature
    git cherry-pick -n a83ecaf17c75734aead366c6de71b6dd42a4a63d

    # mdadm/raid6check: add xmalloc.h to raid6check.c
    git cherry-pick -n e0df6c4c984d564e9e40913727e916a6cd8f466e
}

build() {
    cd ${pkgname}

    make CC="${CHOST}-gcc" CXFLAGS="${CFLAGS}" BINDIR=/usr/bin UDEVDIR=/usr/lib/udev everything
}

package() {
    cd ${pkgname}

    make INSTALL=/usr/bin/install BINDIR=/usr/bin DESTDIR=${pkgdir} UDEVDIR=/usr/lib/udev install

    make SYSTEMD_DIR=${pkgdir}/usr/lib/systemd/system install-systemd

    install -D -m644 ${srcdir}/mdadm.conf ${pkgdir}/etc/mdadm.conf
    install -D -m755 misc/mdcheck ${pkgdir}/usr/share/mdadm/mdcheck

    install -Dm 644 raid6check.8 ${pkgdir}/usr/share/man/man8/raid6check.8
    install -Dm 755 raid6check ${pkgdir}/usr/bin/raid6check
}
