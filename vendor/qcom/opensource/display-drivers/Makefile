# SPDX-License-Identifier: GPL-2.0-only

KBUILD_OPTIONS += DISPLAY_ROOT=$(KERNEL_SRC)/$(M)
KBUILD_OPTIONS += CONFIG_DRM_MSM=m MODNAME?=msm_drm
KBUILD_OPTIONS += KBUILD_EXTRA_SYMBOLS+=$(abspath $(OUT_DIR)/$(M)/../mmrm-driver)/Module.symvers

all:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) INSTALL_MOD_STRIP=1 -C $(KERNEL_SRC) M=$(M) modules_install $(KBUILD_OPTIONS)

%:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $@ $(KBUILD_OPTIONS)

clean:
	rm -f *.o *.ko *.mod.c *.mod.o *~ .*.cmd Module.symvers
	rm -rf .tmp_versions
