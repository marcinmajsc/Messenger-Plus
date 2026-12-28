# MSGPNotifyBridge.dylib is built once for the selected app extensions.
# Only the notification service activates the push handlers.
#
# DELIBERATELY NOT A TARGET OF THE ROOT MAKEFILE. A second target there would
# be packaged into the .deb, and cyan would then inject this dylib into the
# main binary as well, installing the same redirects twice.
#
#   make -C MSGPNotifyBridge/src FINALPACKAGE=1
#   -> MSGPNotifyBridge/src/.theos/obj/MSGPNotifyBridge.dylib

TARGET := iphone:clang:27.3:15.1
ARCHS  := arm64

# Emptied on purpose, overriding anything inherited: this dylib is only ever
# loaded from inside a re-signed .ipa, where the rootless loader-path
# indirection must not apply.
THEOS_PACKAGE_SCHEME :=
THEOS ?= $(HOME)/theos

include $(THEOS)/makefiles/common.mk

LIBRARY_NAME = MSGPNotifyBridge

# Compiled from the main tree, not copied: the app and the extension have to
# resolve the container and the access group with the same code.
MSGPNotifyBridge_FILES = \
	MSGPNotifyBridge.mm \
	../../src/Features/Notifications/MSGPNotificationDedup.m \
	../../src/PluginsInject/Paths.mm \
	../../src/PluginsInject/PluginsInject.mm \
	../../src/PluginsInject/SecRebinds.xm \
	../../src/Core/fishhook/fishhook.c

# A diagnostic build also compiles the tweak's own trace backend, so the
# extension writes into the same file in the shared App-Group container that
# Settings -> Logs reads. Foundation-only, and the only way to see what this
# process did without a Mac attached over USB.
ifeq ($(MSGP_DIAG),1)
MSGPNotifyBridge_FILES += ../../src/Core/MSGPTrace.m
endif

MSGPNotifyBridge_CFLAGS = -fobjc-arc -Wno-deprecated-declarations \
	-I../../src/PluginsInject -I../../src/Features/Notifications -DMSGP_NOTIFY_BRIDGE=1

# Diagnostic build (build.py --debug sets MSGP_DIAG=1): trace the notification
# request and the content Messenger finally hands back. See the root Makefile.
ifeq ($(MSGP_DIAG),1)
MSGPNotifyBridge_CFLAGS += -DMSGP_DIAG=1 -I../../src/Core
endif

# MobileCoreServices provides LSBundleProxy in extension processes.
# The push handlers also require UserNotifications.
MSGPNotifyBridge_FRAMEWORKS = Foundation Security MobileCoreServices UserNotifications

MSGPNotifyBridge_INSTALL_PATH = /Applications/Messenger.app/PlugIns/MessengerNotificationServiceExtension.appex

include $(THEOS_MAKE_PATH)/library.mk
