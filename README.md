# SDS CrossCode and Wind River SingleStep for Motorola 68K, CPU32, and PowerPC

This collection holds Software Development Systems (SDS/SDSI) CrossCode C/C++ cross-compilers and SingleStep debuggers for Motorola 68000 (68K or m68k), CPU32, and PowerPC. The releases are CrossCode 5.4, the 6.52 Starter Kit, CrossCode and SingleStep 7.2 and 7.4, and SingleStep 7.5 for PowerPC. The collection also includes the EST visionCLICK 7.2A demo with CONVERT 7.2C and two PowerPC hardware interface add-ons.

> **To request a kit**, use the contact details at the top of my GitHub profile.

## Original SDS brochures and magazine ads

| CrossCode C launch | SingleStep Debug Suite | SingleStep 7.5 PowerPC |
| --- | --- | --- |
| <a href="brochures/magazines/1988-08-byte-p124.pdf"><img src="brochures/previews/crosscode-c-byte-august-1988-preview.jpg" width="205" alt="SDS CrossCode C launch advertisement showing the boxed compiler for Motorola 68000"></a> | <a href="brochures/magazines/1997-07-embedded-systems-programming-singlestep.jpg"><img src="brochures/previews/singlestep-july-1997-ad-preview.jpg" width="205" alt="Original SDS advertisement for the SingleStep Debug Suite"></a> | <a href="brochures/presentation/sds-japan-singlestep-7.5-powerpc-preview.pdf"><img src="brochures/previews/powerpc-presentation-cover.gif" width="240" alt="SDS Japan cover slide for SingleStep for PowerPC Version 7.5 Preview"></a> |
| SDS in *BYTE*, August 1988, p. 124 | SDS in *Embedded Systems Programming*, July 1997 | SDS Japan cover, archived August 1999.<br>[Open 29-slide PDF](brochures/presentation/sds-japan-singlestep-7.5-powerpc-preview.pdf) · [Download PDF](https://raw.githubusercontent.com/aipolukhin/sds-crosscode-singlestep/main/brochures/presentation/sds-japan-singlestep-7.5-powerpc-preview.pdf) |

## Software in the collection

### CrossCode and SingleStep releases

| Release | Host platform | Target processor | Software included | Media held |
| --- | --- | --- | --- | --- |
| **CrossCode 5.4** · 1993 | DOS on x86 | Motorola 68K, including CPU32 | C compiler, assembler, linker, libraries, library sources, and examples | All three parts of the DOS distribution |
| **CrossCode++ / SingleStep++ 6.52 Starter Kit** · 1995 | DOS on x86 for the command-line tools. Windows 3.1x and Windows 95 for the installer and simulator | Motorola 68K, including CPU32 | Evaluation C/C++ toolchain, assembler, linker, instruction-set simulator, libraries, and examples | Complete three-disk Starter Kit |
| **CrossCode / SingleStep 7.2** · 1997 | Windows on x86 | CrossCode for Motorola 68K, including CPU32. Separate SingleStep packages cover 68K, ColdFire, PowerPC, and M·CORE | C/C++ toolchain, assembler, linker, libraries, library sources, instruction-set simulators, and hardware and monitor-based debugging packages | Installation CD-ROM dated November 11, 1997, volume `SDS_971111S` |
| **CrossCode / SingleStep 7.4** · 1998–1999 | Windows on x86 and Solaris on SPARC. The OEM disc also contains a CrossCode package for HP-UX | CrossCode for Motorola 68K, including CPU32 and CPU32+, and selected ColdFire models. Separate SingleStep packages cover 68K, ColdFire, PowerPC, and M·CORE | OEM C/C++ toolchain, assembler, linker, libraries, and debugger packages | OEM installation disc and companion documentation disc |
| **SingleStep 7.5** · 1999 | Windows on x86 and Solaris on SPARC | PowerPC 4xx, 5xx, 6xx, 7xx, and 8xx, depending on the package | Simulator, hardware and monitor-based debugging, flash utilities, RTOS integrations, and evaluation kits | PowerPC installation disc |

**SDS 7.4** is the latest **68K/CPU32** release in this collection. The **SingleStep 7.5** disc is the **PowerPC** edition.

### EST visionCLICK 7.2A and CONVERT 7.2C

| Release | Host platform | Target processor | Software included | Media held |
| --- | --- | --- | --- | --- |
| **EST visionCLICK 7.2A Demo** with **EST CONVERT 7.2C** | Windows on x86 | CPU32, ColdFire, and selected PowerPC families | visionCLICK debugger, simulator, support for visionICE and visionPROBE, and a post-link object and debug format converter | Complete demo installer with the bundled converter |

Embedded Support Tools (EST) documented PowerPC MPC5xx, MPC8xx, MPC6xx, MPC7xx, and MPC82xx targets for visionCLICK. CONVERT reads formats including ELF, COFF, IEEE-695, a.out, and Motorola S-record, and can output AB/ABX, BDX, or BIN.

### PowerPC hardware interface add-ons

| Add-on | Host platform | Target hardware | Software held |
| --- | --- | --- | --- |
| **Macraigor interface update for SingleStep** | Windows 95 on x86 | PowerPC debug interface | Interface library and Windows driver |
| **PHYTEC interface module for SingleStep** | Windows on x86 | miniMODUL-PPC505 | Host-side interface library |

## CrossCode 68K compiler and SingleStep BDM debugger

CrossCode is a C/C++ cross-compiler toolchain for embedded Motorola 68K development. The 7.4 OEM CD-ROM includes **SingleStep On Chip (68K)** for Background Debug Mode (BDM) and **SingleStep Simulator (68K)** for instruction simulation. Motorola's DragonBall Super VZ development board manual identifies SingleStep 7.4 for the M68SZ328ADS. VectorCAST documentation shows the Diab/SingleStep 68K environment with the Motorola MC68332.

The **CrossCode / SingleStep 7.2** CD-ROM includes the 68K compiler stage `ccm1q`, 68K BDM and monitor-based debugger packages, and instruction-set simulators for 68K, PowerPC, and M·CORE. Extraction verified the file lists and sizes in all 111 InstallShield packages. The CrossCode executables and the three simulators carry the 7.2 version marker.

Historical Wind River documentation lists 68K, CPU32, and CPU32+ target support on Windows 95, 98, NT, and 2000, Solaris 2, and HP-UX. It describes the On-Chip Debugger, Target Monitors, and Agilent Emulation Probe for hardware debugging.

The **SingleStep 7.5 PowerPC** CD includes BDM and other hardware debugger packages, a PowerPC simulator, and integrations for **Tornado/VxWorks, pSOS, and OSE**. One PowerPC Starter Kit includes the **MetaWare High C/C++ 4.0a Demo**.

Period sources use **Software Development Systems (SDS or SDSI)**, **Diab-SDS**, and **Wind River SingleStep**. **Diab Data (DiabData)** compiler families such as **Diab D-CC**, **Diab D-C++**, and the **Wind River Diab Compiler** have their own release numbers.

## SDS, Diab-SDS, and Wind River brochure sources

SDS advertised its **UniWare** 68000 compiler and cross assemblers in *BYTE* as early as [October 1986](brochures/magazines/1986-10-byte-p54.jpg). The collection follows that advertising through CrossCode C, the SingleStep Debug Suite, and the Diab-SDS and Wind River years. Web brochures are available as print editions of the archived product pages.

[SingleStep 7.5 PowerPC preview presentation](brochures/presentation/sds-japan-singlestep-7.5-powerpc-preview.pdf) contains the 29 preserved slides from the [SDS Japan presentation](https://web.archive.org/web/19990828074558id_/http://server.sdsi.co.jp:80/single75.html).

<details>
<summary>Magazine advertisements and directory entries</summary>

| Date | Material | Provenance |
| --- | --- | --- |
| 1986-10, p. 54 | [68000/68010/68020 C compiler and UniWare cross assemblers](brochures/magazines/1986-10-byte-p54.jpg) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://archive.org/download/byte-magazine-1986-10/page/n59.jpg) |
| 1987-06, p. 30 | [UniWare C cross-compiler and macro assemblers](brochures/magazines/1987-06-byte-p30.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198706_Byte_Magazine_Vol_12-06_CAD_Mice_12-MHz_ATs_IBM_PS2_Family.pdf#page=34) |
| 1987-12, p. 30 | [UniWare C-68000 and C-Z80](brochures/magazines/1987-12-byte-p30.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198712_Byte_Magazine_Vol_12-14_AT_Memory_Boards_-_Natural_Language_Processing.pdf#page=34) |
| 1988-01, p. 159 | [UniWare 68000 and Z80 C compiler packages](brochures/magazines/1988-01-byte-p159.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198801_Byte_Magazine_Vol_13-01_Databases.pdf#page=175) |
| 1988-08, p. 124 | [Introducing CrossCode C for the 68000 Microprocessor Family](brochures/magazines/1988-08-byte-p124.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198808_Byte_Magazine_Vol_13-08_25mhz_machines_-_Macintosh_Supplement.pdf#page=148) |
| 1988-11, p. 91 | [CrossCode C compiler selection guide](brochures/magazines/1988-11-byte-p91.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198811_Byte_Magazine_Vol_13-12_Parallel_Processing_-_NeXT_-_Project_Management.pdf#page=113) |
| 1988-12, p. 99 | [CrossCode C toolchain advertisement](brochures/magazines/1988-12-byte-p99.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198812_Byte_Magazine_Vol_13-13_Mac_Supplement_-_Groupware_-_Benchmark_Update.pdf#page=123) |
| 1989-07, p. 91 | [CrossCode C with 68030 and VMS support](brochures/magazines/1989-07-byte-p91.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/198907_Byte_Magazine_Vol_14-07_12_GUIs_LAN_OSes_Distrributed_Processing.pdf#page=99) |
| 1990-01 | [CrossCode C for VMS and the 68000 family](brochures/magazines/1990-01-byte-crosscode-c.pdf) | Software Development Systems, in BYTE (McGraw-Hill) · [Archive source](https://vintageapple.org/byte/pdf/199001_Byte_Magazine_Vol_15-01_Byte_Awards.pdf#page=107) |
| 1997-06 | [SingleStep Debug Suite advertisement](brochures/magazines/1997-06-embedded-systems-programming-singlestep.jpg) | Software Development Systems, in Embedded Systems Programming vol. 10 · [Archive source](https://archive.org/download/EmbeddedSystemsProgramming-Vol10No6OCR/page/n3.jpg) |
| 1997-07 | [SingleStep Debug Suite advertisement](brochures/magazines/1997-07-embedded-systems-programming-singlestep.jpg) | Software Development Systems, in Embedded Systems Programming vol. 10 · [Archive source](https://archive.org/download/EmbeddedSystemsProgramming-Vol10No7OCR/page/n3.jpg) |
| 1998-02-24, p. 54 | [SingleStep Debug Suite product directory entry](brochures/magazines/1998-02-24-electronic-design-p54.pdf) | Electronic Design · [Archive source](https://img.electronicdesign.com/files/base/ebm/electronicdesign/document/2026/10/6ad0e39333540c2ba06e5055-electronicdesign19980224.pdf#page=56) |

</details>

<details>
<summary>SDS, Diab, Wind River, and partner product literature</summary>

| Date | Material | Provenance |
| --- | --- | --- |
| 1997-09-30 | [Accelerated Technology Announces Official Distribution of SDS Tools](brochures/vendor/1997-09-30-ati-sds-distribution.pdf) | Accelerated Technology · [Archive source](https://web.archive.org/web/19981203025325id_/http://www.atinucleus.com:80/pressrel/sdsati.html) |
| Archived 1997-05-14 | [Diab Data Cross Compiler Suites for Embedded 68300 Applications](brochures/vendor/1997-diab-data-68300.pdf) | Diab Data / The Source Guide · [Archive source](https://web.archive.org/web/19970514092941id_/http://www.mwmedia.com:80/motorola/diab6830.htm) |
| Archived 1997-05-14 | [SDS Advanced C and C++ Development Environment](brochures/vendor/1997-sds-development-environment.pdf) | Software Development Systems / The Source Guide · [Archive source](https://web.archive.org/web/19970514093047id_/http://www.mwmedia.com:80/motorola/sdsadvan.htm) |
| 1998-11-10 | [SingleStep for MPC8260 PowerQUICC II](brochures/vendor/1998-11-10-sds-japan-mpc8260.pdf) | Software Development Systems Japan · [Archive source](https://web.archive.org/web/19990828044941id_/http://server.sdsi.co.jp:80/motorola1.html) |
| 1998-11-18 | [Diab Data compilers for Mitsubishi M32R with SingleStep](brochures/vendor/1998-11-18-sds-japan-diab-m32r.pdf) | SDS Japan / Diab Data · [Archive source](https://web.archive.org/web/19990828031917id_/http://server.sdsi.co.jp:80/diab.html) |
| 1999-09-27 | [SingleStep 7.5, RTA Suite 4.3 and Nucleus](brochures/vendor/1999-09-27-diab-sds-singlestep-7.5-nucleus.pdf) | Diab-SDS · [Archive source](https://web.archive.org/web/20000517151113id_/http://www.atinucleus.com:80/pressrel/PDFsr/ATI_DiabSDS.PDF) |
| Archived 1999-10-03 | [EST and SDS product overview](brochures/vendor/1999-est-sds-partnership.pdf) | Embedded Support Tools · [Archive source](https://web.archive.org/web/19991003203547id_/http://www.estc.com:80/partners/SDS.html) |
| Archived 1999-08-28 | [SingleStep 7.4 release announcement](brochures/vendor/1999-sds-japan-singlestep-7.4.pdf) | Software Development Systems Japan · [Archive source](https://web.archive.org/web/19990828065515id_/http://server.sdsi.co.jp:80/single74.html) |
| Archived 2000-08-17 | [Wind River SingleStep 7.4 for 68K](brochures/vendor/2000-wind-river-singlestep-68k.pdf) | Wind River · [Archive source](https://web.archive.org/web/20000817232421id_/http://www.windriver.com:80/pdf/singlestep_68k_ds.pdf) |
| Archived 2001-04-06 | [Diab-SDS partner profile from Accelerated Technology](brochures/vendor/2001-ati-diab-sds-partner-profile.pdf) | Accelerated Technology · [Archive source](https://web.archive.org/web/20010406012108id_/http://www.atinucleus.com:80/partners/new_bw/diab_sds52.htm) |
| Archived 2002-06-19 | [Wind River Japan SingleStep product catalog](brochures/vendor/2002-wind-river-japan-singlestep.pdf) | Wind River Japan · [Archive source](https://web.archive.org/web/20020619043218id_/http://www.windriver.co.jp:80/product/prod_family/embed_tools/singlestep/singlestep.html) |
| Archived 2002-08-14 | [Wind River SingleStep for 68K, CPU32, and CPU32+](brochures/vendor/2002-wind-river-singlestep-68k-product-page.pdf) | Wind River · [Archive source](https://web.archive.org/web/20020814124023id_/http://www.windriver.com:80/products/html/singlestep_68k_ds.html) |
| Archived 2003-01-08 | [Nucleus PLUS evaluation kits with SingleStep](brochures/vendor/2003-ati-nucleus-evaluation-kits.pdf) | Accelerated Technology · [Archive source](https://web.archive.org/web/20030108194545id_/http://www.acceleratedtechnology.com:80/all_access/eval_kits.html) |
| Undated | [visionCLICK 7.0 C/C++ Source-Level Debugger for Windows, Rev. 1.6](brochures/vendor/est-visionclick-7.0-rev-1.6.pdf) | Embedded Support Tools · [Archive source](https://archive.org/details/windriver_arm7_sbc) |

</details>
