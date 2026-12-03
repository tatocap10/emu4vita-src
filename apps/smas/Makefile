TARGET = SMAS

APP_NAME         := Super Mario All-Stars
APP_NAME_EXT     := 
APP_DIR_NAME     := smas
CORE_FILE_NAME   := chimerasnes

SFO_TITLE_NAME   := Super Mario All-Stars
SFO_TITLE_ID     := SMASVITA1

CORE_SOFTWARE    := Nintendo - SNES / SFC

MAKEFILE_PATH      := $(abspath $(lastword $(MAKEFILE_LIST)))
MAKEFILE_DIR       := $(dir $(MAKEFILE_PATH))

APP_DIR            := $(patsubst %/,%, $(MAKEFILE_DIR))
SOURCE_DIR         := $(APP_DIR)/../../source
CORE_DIR           := $(APP_DIR)/../../cores/$(CORE_FILE_NAME)
CORE_MAKEFILE_DIR  := $(CORE_DIR)
CORE_MAKEFILE_NAME := Makefile

WANT_DISPLAY_ROTATE :=

CORE_ARGS := 

CORE_DEFINES := \
	-DCHIMERASNES_BUILD \
	-DSFC_BUILD

include $(SOURCE_DIR)/Makefile.common
CFLAGS += -DAUTO_BOOT_ROM_PATH='"$(call shell_escape,ux0:roms/Super Mario All-Stars + Super Mario World (USA).sfc)"'
