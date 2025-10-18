NAME	= netns
VERSION	?= 0.0
PKG	?= $(NAME)_$(VERSION)_all.deb

all:

deb: files
	$(eval SIZE = $(shell du -sk $(TMPDIR) | sed 's/^\([0-9]\+\).*/\1/'))
	$(shell sed -i "s/INSTALL_SIZE/$(SIZE)/" $(TMPDIR)/DEBIAN/control)
	$(shell sed -i "s/INSTALL_VERSION/$(VERSION)/" $(TMPDIR)/DEBIAN/control)
	dpkg-deb --build $(TMPDIR) $(PKG)
	rm -rf $(TMPDIR)

files: temp
	cp -av ../DEBIAN $(TMPDIR)/
	cp -av EXAMPLE $(TMPDIR)/etc/netns/
	cp -av service $(TMPDIR)/usr/lib/systemd/system/netns@.service
	cp -av README $(TMPDIR)/usr/share/doc/netns/

temp:
	$(eval TMPDIR = $(shell mktemp -d))
	mkdir -p $(TMPDIR)/etc/netns
	mkdir -p $(TMPDIR)/usr/lib/systemd/system
	mkdir -p $(TMPDIR)/usr/share/doc/netns
