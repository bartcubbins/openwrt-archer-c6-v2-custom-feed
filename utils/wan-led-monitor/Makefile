# SPDX-License-Identifier: MIT
# Copyright (C) 2025 Pavel Dubrova <pashadubrova@gmail.com>

include $(TOPDIR)/rules.mk

PKG_NAME:=wan-led-monitor
PKG_VERSION:=2.0
PKG_RELEASE:=1

PKG_MAINTAINER:=Pavel Dubrova <pashadubrova@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/wan-led-monitor
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Stock-like WAN LED (off / amber / green)
  DEPENDS:=+swconfig +jsonfilter
  PKGARCH:=all
endef

define Package/wan-led-monitor/description
  Drives the WAN LEDs of TP-Link Archer C6 v2 like the stock firmware:
  off without cable, amber without internet, green when online.
endef

define Package/wan-led-monitor/conffiles
/etc/config/wan-led-monitor
endef

define Build/Compile
endef

define Package/wan-led-monitor/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) ./files/usr/sbin/wan-led-monitor $(1)/usr/sbin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/wan-led-monitor $(1)/etc/init.d/
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/etc/config/wan-led-monitor $(1)/etc/config/
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/etc/uci-defaults/90-wan-led-monitor $(1)/etc/uci-defaults/
endef

$(eval $(call BuildPackage,wan-led-monitor))
