# Builds RealtekRTL8111.kext with plain clang + MacKernelSDK (no Xcode here).
# Usage (from hp-build/): make SDK=<MacKernelSDK 3f75008> [OUT=<fresh dir>]
# Mirrors the Xcode target: 6 sources, prefix header, MODULE_START/STOP 0.
SRC     ?= ..
OUT     ?= build
SDK     ?= $(error set SDK=<acidanthera/MacKernelSDK checkout, 3f75008>)
# Official 3.0.4 release Info.plist (the source one has unexpanded Xcode variables).
PLIST   ?= official-3.0.4-Info.plist
D       := $(SRC)/RealtekRTL8111
KEXT    := $(OUT)/RealtekRTL8111.kext
OBJ     := $(OUT)/obj
RESDIR  := $(shell xcrun clang -print-resource-dir)
CCKEXT  := $(firstword $(wildcard $(RESDIR)/lib/darwin/libclang_rt.cc_kext.a) -lcc_kext)
ARCH    := -arch x86_64 -mmacosx-version-min=10.15
COMMON  := $(ARCH) -mkernel -nostdinc -fno-builtin -fno-common -Os \
           -DKERNEL -DKERNEL_PRIVATE -DDRIVER_PRIVATE -DAPPLE -DNeXT \
           -I$(SDK)/Headers -I$(D) -ffile-prefix-map=$(CURDIR)=. \
           -Wno-everything
CXXFLAGS := $(COMMON) -std=gnu++17 -fapple-kext -fno-rtti -fno-exceptions -include $(D)/RealtekRTL8111-V2-Prefix.pch
CFLAGS   := $(COMMON) -std=gnu17
SRCS    := RealtekRTL8111 RealtekRTL8111Hardware RealtekRTL8111Linux-804704 RealtekRTL8111Setup RealtekRTL8111VTD RealtekRxPool
OBJS    := $(SRCS:%=$(OBJ)/%.o) $(OBJ)/kmod_info.o

all: $(KEXT)
$(OBJ):
	mkdir -p $@
$(OBJ)/%.o: $(D)/%.cpp $(wildcard $(D)/*.h*) | $(OBJ)
	xcrun clang++ $(CXXFLAGS) -c $< -o $@
$(OBJ)/kmod_info.c: | $(OBJ)
	printf '#include <mach/mach_types.h>\nextern kern_return_t _start(kmod_info_t *, void *);\nextern kern_return_t _stop(kmod_info_t *, void *);\nKMOD_EXPLICIT_DECL(com.insanelymac.RealtekRTL8111, "3.0.4", _start, _stop)\n__private_extern__ kmod_start_func_t *_realmain = 0;\n__private_extern__ kmod_stop_func_t *_antimain = 0;\n__private_extern__ int _kext_apple_cc = __APPLE_CC__;\n' > $@
$(OBJ)/kmod_info.o: $(OBJ)/kmod_info.c
	xcrun clang $(CFLAGS) -c $< -o $@
$(KEXT): $(OBJS) $(PLIST)
	mkdir -p $@/Contents/MacOS
	xcrun clang++ $(OBJS) $(ARCH) -mkernel -nostdlib -Xlinker -kext -Xlinker -export_dynamic \
	  -Xlinker -no_uuid $(SDK)/Library/x86_64/libkmod.a $(CCKEXT) -o $@/Contents/MacOS/RealtekRTL8111
	strip -x $@/Contents/MacOS/RealtekRTL8111
	cp $(PLIST) $@/Contents/Info.plist
	plutil -lint $@/Contents/Info.plist
