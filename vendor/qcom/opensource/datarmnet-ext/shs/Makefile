KERNEL_SRC ?= /lib/modules/$(shell uname -r)/build

KBUILD_OPTIONS := RMNET_SHS_ROOT=$(PWD)
KBUILD_OPTIONS += MODNAME?=rmnet_shs
KBUILD_OPTIONS += RMNET_CORE_INC_DIR=$(abspath $(KERNEL_SRC)/$(M)/../../datarmnet/core)
KBUILD_OPTIONS += KBUILD_EXTRA_SYMBOLS=$(abspath $(OUT_DIR)/$(M)/../../datarmnet/core)/Module.symvers
M ?= $(shell pwd)

all:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS)

modules_install:
	$(MAKE) INSTALL_MOD_STRIP=1 -C $(KERNEL_SRC) M=$(M) modules_install $(KBUILD_OPTIONS)

clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) clean
