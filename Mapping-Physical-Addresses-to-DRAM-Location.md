## DRAM Address Spaces

In order to understand how physical addresses are mapped to corresponding physical components (bank/rank/subarray/mat) it is necessary to understand how the address range is split across them (and the parameters which allow for setting the appropriate component sizes).

- Total DRAM Capacity in MB: `uint64_t deviceCapacity = deviceSize / (1024 * 1024) * devicesPerRank * ranksPerChannel;` (see [gem5 Source Code](https://github.com/gem5/gem5/blob/ddd4ae35adb0a3df1f1ba11e9a973a5c2f8c2944/src/mem/dram_interface.cc#L680))
- DRAM is split across modules: 
   - ! be aware of Single-Channel vs Dual-Channel (hence not necessarily `nr_dram_channels==nr_dram_modules`)

### Subarray/Mat Level

Gem5 currently does not model the subarray/mat level of DRAMs which is required to ensure that PuD-operations are actually executed within the same mat. We extended gem5 to also model the mat structure of a DRAM by adding the following parameters:

Some info about common parameters for the number of rows/columns of mats can be found in [1]:
> "A DRAM subarray is composed of multiple
> (e.g., 32–128) smaller 2D arrays of 512–1024 DRAM rows and
> 512–1024 columns, called DRAM mats [109, 112, 197, 203]."

REMINDER: "MIMDRAM only allows a PUD operation to be executed in a
physically contiguous set of DRAM mats" [1] Chap4.2

- [ ] how are address split across contiguous mats?

## Limitations

- we currently onlu support single-channel configurations
   - [ ] TODO: check gem5's support for multiple channels (`pseudo_channel` variable seems sus: always=0 in `DRAMInterface::decodePacket()`?)
- gem5 seems to not model modules - so we'll restrict ourselves to a single DRAM Module for now

## TODOs

Look into cacti, which does include simulation at subarray/mat-level (?)

## References

- [1] [MIMDRAM: An End-to-End Processing-Using-DRAM System for High-Throughput, Energy-Efficient and Programmer-Transparent Multiple-Instruction Multiple-Data Processing](https://arxiv.org/pdf/2402.19080)