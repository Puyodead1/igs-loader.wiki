An ordinary RIFF WAV, padded to a multiple of 16 bytes and encrypted with the FPGA asset cipher ([[Sound Crypto]]; masks in [[Keys]]).

| Game | Files |
| --- | --- |
| Harpoon Lagoon, Ocean Party, Fish Hunter Final 6, Fish Hunter 6 M607CN | `<game>/sound/*.wav` |

The other Fish-engine sets ship plain WAVs. The game decrypts the whole file through `/dev/pccard0` and hands it to `Mix_LoadWAV_RW`; the RIFF size excludes the padding.

## igs-assets

`fpga-wav` (claimed only after decryption with the set's mask): the plain WAV, padding cut; `index.json` with the format, channels, rate, bits and data size.
