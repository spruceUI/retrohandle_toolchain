AISOS_Pocket_Ais_RG43APRO_f71493-20261024_EMMC_update.img.gz is a maskrom image, not emmc dump

Power off the device, then hold vol up and plugin via usb

sudo upgrade_tool ld // Verify rockusb in maskrom or loader mode

sudo upgrade_tool uf <path/to/img>

The official cross-compilation toolchain for building native Linux applications on PocketAIS.