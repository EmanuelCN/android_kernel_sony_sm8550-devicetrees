# SPDX-License-Identifier: GPL-2.0

KALAMA_BASE_DTB += ../qcom/kalama.dtb ../qcom/kalama-v2.dtb ../qcom/kalama-sg.dtb
KALAMA_APQ_BASE_DTB += ../qcom/kalamap.dtb ../qcom/kalamap-v2.dtb ../qcom/kalamap-sg.dtb

SOMC_KALAMA_BOARDS-$(CONFIG_MACH_SONY_PDX234) += kalama-yodo-pdx234_generic-overlay.dtbo
SOMC_KALAMA_BOARDS-$(CONFIG_MACH_SONY_PDX237) += kalama-yodo-pdx237_generic-overlay.dtbo

ifeq ($(CONFIG_ARCH_KALAMA), y)
dtb-y += $(SOMC_KALAMA_BOARDS-y) $(KALAMA_BASE_DTB) $(KALAMA_APQ_BASE_DTB)
endif

always-y	:= $(dtb-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
