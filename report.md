# PAR2 Release 1.1 — Generation Resource-Bound Source Investigation

## A. Executive conclusion
A reliable pre-execution upper bound appears possible.
The `par2cmdline-turbo` implementation strictly pre-calculates the exact logical byte size of all output files before any target files are created or recovery data is generated. Temporary files are almost non-existent (a 4 KB test file `checkfilename` is created and deleted before any processing begins). All final target `.par2` volumes are instantiated and logic-allocated via `DiskFile::Create()` using precise offset/length calculations.

Because `par2cmdline-turbo` knows exactly how many source files, packets, and recovery blocks it needs, it statically determines the volume-distribution (e.g. `scVariable`, `scUniform`, `scLimited`) and perfectly bounds the output bytes required. By understanding this calculation, the consuming application can simulate the identical math to generate a reliable byte-level upper bound to fail-close before executing.

## B. Creation call graph
- `main()` / `wmain()` (`src/par2cmdline.cpp`)
- `par2create()` (`src/libpar2.cpp`)
- `Par2Creator::Process()` (`src/par2creator.cpp`)
  - `CheckBasepath()` creates and deletes a 4 KB `.check.par2` file to test write permissions.
  - `ComputeBlockCount()` determines block size and total block count.
  - `ComputeRecoveryFileCount()` determines the number of recovery volume files required based on redundancy and scheme.
  - `CalculateProcessBlockSize()` determines the memory chunking constraints (no disk impact).
  - `OpenSourceFiles()` hashes the source files and instantiates source block structs.
  - `CreateMainPacket()` creates the `MainPacket`.
  - `CreateCreatorPacket()` creates the `CreatorPacket`.
  - `InitialiseOutputFiles()` calculates exact lengths and distributions for all packets across the recovery files, calling `DiskFile::Create(filename, offset)`. This sets file sizes on disk.
  - `ProcessData()` computes the RS matrix via ParPar backend and writes directly to pre-allocated `.par2` files.
  - `WriteRecoveryPacketHeaders()`, `WriteCriticalPackets()` fill headers.
  - `CloseFiles()` finishes operations.

## C. Disk-output model
### Output files
1. `[name].par2`
   - The index file. Contains exactly one instance of the `MainPacket`, `CreatorPacket`, and one copy of each `FileDescriptionPacket` and `FileVerificationPacket` for the source files. Contains 0 `RecoveryBlockPacket`s.
2. `[name].vol[Exponent]+[Count].par2`
   - The volume files. Contain combinations of Recovery Data Blocks, and duplicated sets of the critical packets depending on the `count` of recovery blocks in the volume.

### Temporary files
- No staging, intermediate block, or `.tmp` files are used.
- A single 4 KB dummy file `[name].check.par2` is created and unlinked at the very beginning of the process in `Par2Creator::CheckBasepath()`. Its lifetime is exceptionally short and finishes long before main recovery volume creation.

## D. Candidate upper-bound equation
The maximum disk usage is determined by the exact byte size of the packets placed into the output files.

**Definitions:**
- `N_s`: Number of source files.
- `B_s`: Block size (bytes).
- `N_r`: Number of recovery blocks.
- `F_r`: Number of recovery files (volumes).

**Packet sizes:**
- `Size_Header` = 64 bytes (`sizeof(PACKET_HEADER)`)
- `Size_Creator` = 64 bytes (`sizeof(CREATORPACKET)`) + aligned client string length
- `Size_Main` = 76 bytes (`sizeof(MAINPACKET)`) + `N_s` * 16 (`sizeof(MD5Hash)`)
- `Size_Desc(i)` = 120 bytes (`sizeof(FILEDESCRIPTIONPACKET)`) + aligned filename length of source file `i`
- `Size_Verif(i)` = 80 bytes (`sizeof(FILEVERIFICATIONPACKET)`) + (source file `i` size / `B_s` rounded up) * 20 (`sizeof(FILEVERIFICATIONENTRY)`)

- `Size_Critical` = `Size_Main` + `Size_Creator` + Sum( `Size_Desc(i)` + `Size_Verif(i)` ) for all `i`.

**Volume Allocation Strategy (`Par2Creator::InitialiseOutputFiles`):**
For any given volume `v` out of `F_r` volumes, containing `C_v` recovery blocks:
- The number of copies of the critical packets is exponentially calculated based on `C_v`: `copies = floor(log2(C_v)) + 1` (via `for (u32 t=count; t>0; t>>=1) copies++;`).
- Critical packet size in volume `v`: `Size_Critical_v` = `Size_Critical` * `copies`.
- The number of recovery packets in volume `v` is `C_v`. Each requires `Size_Rec_Packet` = 68 bytes (`sizeof(RECOVERYBLOCKPACKET)`) + `B_s`.
- Each volume ALSO gets one extra append of `Size_Creator`.

**Upper Bound:**
`MaxDiskUsage_Logical = Size_Critical (for the index file) + Sum_over_v ( Size_Critical * copies(C_v) + C_v * (68 + B_s) + Size_Creator )`

**Safety Bound:**
While `MaxDiskUsage_Logical` provides the exact logical bytes written, the physical footprint could be slightly higher due to filesystem allocation unit / block sizing.
- `SafetyBound` = `(F_r + 1) * Filesystem_Cluster_Size`

Thus, a conservative upper bound:
`MaxDiskUsage = MaxDiskUsage_Logical + SafetyBound`

## E. Unbounded or uncertain quantities
None. Every aspect of the logical packet sizes and recovery block mapping is known deterministically before `ProcessData()` operates. The only variance comes from the local filesystem cluster/block allocation size rounding up sparse allocations or file terminations.

## F. Evidence index
| Claim | Source File | Symbol/Function | Relevant Expression/Behavior | Evidence Classification |
|---|---|---|---|---|
| Repository Commit | (git output) | `git rev-parse HEAD` | `a30ff8cc...` | **CONFIRMED_FROM_CODE** |
| Pre-execution logical allocation | `src/par2creator.cpp` | `Par2Creator::InitialiseOutputFiles()` | `if (!recoveryfile->Create(fileallocation->filename, offset))` | **CONFIRMED_FROM_CODE** |
| `scLimited`, `scVariable` distribution | `src/par2creator.cpp` | `Par2Creator::InitialiseOutputFiles()` | `case scLimited: case scVariable:` | **CONFIRMED_FROM_CODE** |
| File space allocation (Windows) | `src/diskfile.cpp` | `DiskFile::Create()` | `SetFilePointer(...)` / `SetEndOfFile(...)` reserves logical bounds as sparse EOF | **CONFIRMED_FROM_CODE** |
| File space allocation (POSIX) | `src/diskfile.cpp` | `DiskFile::Create()` | `fseek(...)` / `fwrite(&_filesize, 1, 1, file)` creates logical sparse bounds without full physical reservation | **CONFIRMED_FROM_CODE** |
| No `.tmp` staging files | `src/diskfile.cpp`, `src/par2creator.cpp` | `DiskFile::Create()`, `Par2Creator::ProcessData()` | Disk files are pre-allocated with final sizes. No calls exist to create `.tmp` or renaming logic. | **DERIVED_FROM_CODE** |
| Dummy `.check.par2` file lifetime | `src/par2creator.cpp` | `Par2Creator::CheckBasepath()` | `diskfile->Create(...)` / `diskfile->Delete()` before main run | **CONFIRMED_FROM_CODE** |
| Number of copies of critical packets | `src/par2creator.cpp` | `Par2Creator::InitialiseOutputFiles()` | `for (u32 t=count; t>0; t>>=1) copies++;` | **CONFIRMED_FROM_CODE** |
