## SPDX-License-Identifier: BSD-3-Clause
##
## Copyright 2025 NXP
## Copyright 2026 Variscite
##

DDR_CONFIG ?= lpddr5_8gb_4266mbps_train_timing
OBJS  += $(OUT)/$(DDR_CONFIG).o

VPATH += boards/$(SOM)/ddr

FLAGS += -DOEI_DDR_CONFIG=\"$(DDR_CONFIG)\"
