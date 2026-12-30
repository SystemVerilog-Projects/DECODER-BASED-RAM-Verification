# Decoder-Based RAM Verification using SystemVerilog

![Language](https://img.shields.io/badge/Language-SystemVerilog-blue)
![Simulator](https://img.shields.io/badge/Simulator-QuestaSim%2010.7c-green)
![Methodology](https://img.shields.io/badge/Testbench-Class--based%20(non--UVM)-orange)

A class-based SystemVerilog verification environment for a 128 x 8 synchronous RAM built from four decoder-selected blocks. Stimulus, driving, monitoring, prediction and checking are separate classes that communicate through mailboxes. UVM is not used.

## Contents

- [Design specification](#design-specification)
- [DUT architecture](#dut-architecture)
- [Testbench architecture](#testbench-architecture)
- [Mailbox architecture](#mailbox-architecture)
- [Verification flow](#verification-flow)
- [Components](#components)
- [Reference model and scoreboard](#reference-model-and-scoreboard)
- [Simulation results](#simulation-results)
- [How to run](#how-to-run)
- [SystemVerilog concepts used](#systemverilog-concepts-used)
- [Current limitations](#current-limitations)

## Design specification

| Item | Value |
|---|---|
| DUT module | `decoder_based_RAM` |
| Capacity | 128 locations x 8 bits |
| Organisation | `mem_block0` to `mem_block3`, 32 x 8 each |
| Address | `addr[6:0]` |
| Block select | `addr[6:5]` decoded into one-hot `cs[3:0]` |
| Location select | `word_addr = addr[4:0]` |
| Write | On `posedge clk` when `we` is 1 |
| Read | Registered: `rd_data` and `valid` update on `posedge clk` when `re` is 1 |
| Reset | `rst_n`, active low, asynchronous. Clears all four blocks, `rd_data` and `valid` |

## DUT architecture

```mermaid
flowchart LR
    ADDR["addr 6 to 0"]
    ADDR -->|"addr 6 to 5"| DEC["2-to-4 decoder<br/>cs 3 to 0"]
    ADDR -->|"addr 4 to 0"| WA["word_addr"]

    WD["wr_data 7 to 0"]
    WE["we"]

    subgraph MEM["Memory array"]
        B0["mem_block0<br/>addr 0 to 31"]
        B1["mem_block1<br/>addr 32 to 63"]
        B2["mem_block2<br/>addr 64 to 95"]
        B3["mem_block3<br/>addr 96 to 127"]
    end

    DEC -->|"cs = 0001"| B0
    DEC -->|"cs = 0010"| B1
    DEC -->|"cs = 0100"| B2
    DEC -->|"cs = 1000"| B3
    WA --> MEM
    WD --> MEM
    WE --> MEM

    MEM --> RREG["Read register<br/>case on cs"]
    RE["re"] --> RREG
    CLK["clk"] --> MEM
    CLK --> RREG
    RST["rst_n"] --> MEM
    RST --> RREG
    RREG --> RD["rd_data 7 to 0"]
    RREG --> VALID["valid"]
```

**Example:** address 95 is `7'b10_11111`. The upper bits `10` set `cs = 4'b0100`, so `mem_block2` is selected. The lower bits `11111` select location 31 in that block.

`valid` goes high for a clock in which `re` was sampled high, and returns to 0 when `re` is low.

## Testbench architecture

`top` creates the clock, the interface `intf`, the DUT and a `ram_test`. `ram_test` creates `ram_environment`, which builds all mailboxes and verification components.

```mermaid
flowchart TB
    subgraph TOP["module top"]
        subgraph TEST["ram_test"]
            subgraph ENV["ram_environment"]
                GEN["ram_generator<br/>gen"]
                WDRV["ram_write_driver<br/>wr_drv"]
                RDRV["ram_read_driver<br/>rd_drv"]
                WMON["write_monitor<br/>wr_mon"]
                RMON["ram_read_monitor<br/>rd_mon"]
                RM["ram_ref_model<br/>rm"]
                SB["ram_scoreboard<br/>sb"]
            end
        end
        IF["ram_if<br/>intf"]
        DUT["decoder_based_RAM<br/>dut"]
    end

    GEN -->|"wr_mbx"| WDRV
    GEN -->|"rd_mbx"| RDRV
    WDRV -->|"wr_done_mbx"| GEN

    WDRV -->|"rst_n, we, re, addr, wr_data"| IF
    RDRV -->|"re, addr"| IF
    IF -->|"inputs"| DUT
    DUT -->|"rd_data, valid"| IF

    IF -->|"mon_cb: we, addr, wr_data"| WMON
    IF -->|"mon_cb: re, addr, rd_data, valid"| RMON

    WMON -->|"rm_wr_mbx"| RM
    WMON -->|"sb_wr_mbx"| SB
    RMON -->|"rm_rd_mbx (new object req)"| RM
    RMON -->|"sb_rd_mbx (actual)"| SB
    RM -->|"sb_exp_mbx (expected)"| SB
```

### Interface `ram_if`

| Clocking block | Used by | Outputs | Inputs |
|---|---|---|---|
| `wr_cb` | `ram_write_driver` | `we`, `wr_data`, `addr` | none |
| `rd_cb` | `ram_read_driver` | `re`, `addr` | `rd_data`, `valid` |
| `mon_cb` | `write_monitor`, `ram_read_monitor` | none | `we`, `re`, `addr`, `wr_data`, `rd_data`, `valid` |

All three are clocked on `posedge clk`, with `#1` skews: inputs are sampled 1 ns before the edge and outputs are driven 1 ns after it. This avoids races between the testbench and the DUT.

The interface also declares the modports `WRITE_DRV`, `READ_DRV`, `WR_MON` and `RD_MON`. The classes currently hold an unrestricted `virtual ram_if` handle, so the modports are not enforced.

## Mailbox architecture

All mailboxes are declared and created in `ram_environment`. They are typed and unbounded.

| Mailbox | Type | Sender | Receiver | Purpose |
|---|---|---|---|---|
| `wr_mbx` | `transaction` | `ram_generator` | `ram_write_driver` | Write stimulus |
| `rd_mbx` | `transaction` | `ram_generator` | `ram_read_driver` | Read stimulus |
| `wr_done_mbx` | `bit` | `ram_write_driver` | `ram_generator` | One token per completed write |
| `sb_wr_mbx` | `transaction` | `write_monitor` | `ram_scoreboard` | Observed writes, for counting |
| `rm_wr_mbx` | `transaction` | `write_monitor` | `ram_ref_model` | Observed writes, to update the model memory |
| `sb_rd_mbx` | `transaction` | `ram_read_monitor` | `ram_scoreboard` | Actual read results |
| `rm_rd_mbx` | `transaction` | `ram_read_monitor` | `ram_ref_model` | Read requests (address only) |
| `sb_exp_mbx` | `transaction` | `ram_ref_model` | `ram_scoreboard` | Expected read results |

Mailboxes keep the classes independent: a sender does not need a handle to the receiver, `get()` blocks until data arrives, and items are received in the order they were sent.

### Object handles and copies

A mailbox passes an object **handle**, not a copy.

- `write_monitor` puts the **same** object into `sb_wr_mbx` and `rm_wr_mbx`. This is safe here because neither receiver modifies it.
- `ram_read_monitor` creates a **second** object, `req`, for `rm_rd_mbx`. The reference model writes `rd_data` and `valid` into the object it receives. With a shared handle it would overwrite the DUT's actual result, and the data check could no longer fail.

## Verification flow

```mermaid
sequenceDiagram
    participant G as ram_generator
    participant D as drivers
    participant I as ram_if and DUT
    participant M as monitors
    participant R as ram_ref_model
    participant S as ram_scoreboard

    D->>I: reset for 4 clocks
    Note over G,S: Phase 1, random writes
    G->>D: wr_mbx
    D->>I: we, addr, wr_data
    I->>M: sampled write
    M->>R: rm_wr_mbx
    M->>S: sb_wr_mbx
    D->>G: wr_done_mbx
    Note over G,S: Phase 2 read-back, then phase 3 random reads
    G->>D: rd_mbx
    D->>I: re, addr
    I->>M: rd_data, valid
    M->>R: rm_rd_mbx
    M->>S: sb_rd_mbx
    R->>S: sb_exp_mbx
```

1. **Initialisation.** `top` starts a clock with a 10 ns period and instantiates `intf` and `dut`. A second `initial` block calls `$fatal` at 100000 ns as a hang timeout.
2. **Test construction.** `test = new(intf)` creates `ram_environment` with `num_writes = 20` and `num_reads = 20`, passing the virtual interface.
3. **Build.** `env.build()` creates the eight mailboxes, then constructs `gen`, `wr_drv`, `rd_drv`, `wr_mon`, `rd_mon`, `rm` and `sb`.
4. **Reset.** `env.run()` first calls `wr_drv.reset()`, which holds `rst_n` low and the other inputs at 0 for 4 clocks.
5. **Start background processes.** `fork ... join_none` launches eight tasks and continues without waiting: `wr_drv.run()`, `rd_drv.run()`, `wr_mon.run()`, `rd_mon.run()`, `rm.run_writes()`, `rm.run_reads()`, `sb.run_writes()` and `sb.run_check()`.
6. **Phase 1: writes.** `gen.run()` sends 20 randomized writes, then collects 20 tokens from `wr_done_mbx`, so no read starts before the writes have been driven.
7. **Phase 2: read-back.** 20 reads of the addresses stored in the queue `written_addr`.
8. **Phase 3: random reads.** 20 reads using `$urandom_range(127,0)`. These can hit written or unwritten locations.
9. **Monitoring, prediction and checking** run in parallel with steps 6 to 8.
10. **Completion.** The environment waits until `sb.pass_count + sb.fail_count == 2*num_reads` (40), then waits 2 more clocks.
11. **Report.** `report()` prints the counts and the verdict, control returns to `top`, and `$finish` ends the simulation.

## Components

### `transaction`

The data object passed between components.

| Field | Declaration | Meaning |
|---|---|---|
| `op` | `op_t` (`WRITE`, `READ`) | Operation type |
| `addr` | `rand logic [6:0]` | Address |
| `wr_data` | `rand logic [7:0]` | Write data |
| `rd_data` | `logic [7:0]` | Read data, observed or predicted |
| `valid` | `logic` | Read valid, observed or predicted |

`print(tag)` displays the fields with the simulation time.

### `ram_generator`

- **Responsibility:** create the stimulus for all three phases.
- **Inputs:** `num_writes`, `num_reads`, and tokens from `wr_done_mbx`.
- **Outputs:** transactions on `wr_mbx` and `rd_mbx`.
- **Detail:** the local tasks `send_write()`, `wait_writes_done()` and `send_read()` implement the phases. A failed `randomize()` stops the simulation with `$fatal`.

### `ram_write_driver`

- **Responsibility:** apply reset and drive write cycles.
- **Input:** transactions from `wr_mbx`.
- **Outputs:** `we`, `addr`, `wr_data` through `wr_cb` (`rst_n` and `re` are also driven during reset), and a token on `wr_done_mbx`.
- **Detail:** `drive()` asserts `we` for one clock and then returns the write signals to 0. `txn_count` counts completed writes.

### `ram_read_driver`

- **Responsibility:** drive read cycles.
- **Input:** transactions from `rd_mbx`.
- **Outputs:** `re` and `addr` through `rd_cb`.
- **Detail:** `drive()` asserts `re` for one clock. The driver does not capture the result; that is the read monitor's job.

### `write_monitor`

- **Responsibility:** passively observe write cycles.
- **Input:** `mon_cb.we`, `mon_cb.addr`, `mon_cb.wr_data`.
- **Outputs:** `sb_wr_mbx` and `rm_wr_mbx`.
- **Detail:** when `we === 1'b1`, it builds a new `transaction` and increments `observed_count`.

### `ram_read_monitor`

- **Responsibility:** passively observe read cycles.
- **Input:** `mon_cb.re`, `mon_cb.addr`, `mon_cb.rd_data`, `mon_cb.valid`.
- **Outputs:** the actual result on `sb_rd_mbx` and the request `req` on `rm_rd_mbx`.
- **Detail:** the RAM read is registered, so the address is captured in the `re` cycle and the data one clock later.

```systemverilog
txn.addr=vif.mon_cb.addr;
@(vif.mon_cb);          // data comes one clock later
txn.rd_data=vif.mon_cb.rd_data;
txn.valid=vif.mon_cb.valid;
```

### `ram_ref_model` and `ram_scoreboard`

Described in the next section.

### `ram_environment` and `ram_test`

`ram_environment` owns the mailboxes and components, connects them in `build()`, sequences execution in `run()` and prints the result in `report()`. `ram_test` sets the transaction counts and calls `build()` and `run()`.

## Reference model and scoreboard

### Prediction

`ram_ref_model` keeps a flat array, `logic [7:0] mem [0:127]`, initialised to `8'h00` in its constructor to match the DUT after reset. It does not copy the four-block structure, so it predicts behaviour independently of the DUT's decoder.

| Task | Action |
|---|---|
| `run_writes()` | Gets from `rm_wr_mbx`, executes `mem[txn.addr]=txn.wr_data`, increments `wr_processed` |
| `run_reads()` | Gets from `rm_rd_mbx`, sets `txn.rd_data=mem[txn.addr]` and `txn.valid=1'b1`, increments `rd_processed`, puts to `sb_exp_mbx` |

### Checking

`run_check()` takes one item from `sb_rd_mbx` (actual) and one from `sb_exp_mbx` (expected), then calls `check()`. The two stay paired because both originate from the same observed read and mailboxes preserve order.

| Compared field | Operator | What a mismatch can indicate |
|---|---|---|
| `addr` | `===` | Actual and expected streams are out of step |
| `rd_data` | `===` | Wrong data, decoding error or lost write |
| `valid` | `===` | `valid` not asserted with the read data |

If all three match, `pass_count` increments; otherwise `fail_count` increments and both values are printed. `===` is used so that `X` or `Z` values cannot pass by accident.

`sb.run_writes()` only counts observed writes in `wr_count`. Write correctness is checked indirectly, when the data is read back.

### Why there are two read phases

| Phase | Addresses | Intent |
|---|---|---|
| Read-back | Every written address | Confirms stored data is returned correctly |
| Random reads | Any of 0 to 127 | Also checks that unwritten locations still hold the reset value 0 |

The scoreboard applies the same `check()` to both.

### Final verdict

```systemverilog
if(sb.fail_count==0 && sb.wr_count==num_writes) $display("TEST PASSED");
else $display("TEST FAILED");
```

The `wait` in `run()` ensures that all 40 reads have been checked before this point.

## Simulation results

Simulated with **QuestaSim-64 10.7c**. Full log: [`SIMULATION/transcript`](SIMULATION/transcript).

```text
# [WR_MON] t=315 op=WRITE addr=107 wr_data=140 rd_data=x valid=x
# [RM] WRITE ADDRESS=107 DATA=140 BLOCK=3
...
# [RD_MON] t=705 op= READ addr=107 wr_data=x rd_data=140 valid=1
# [SB] PASS addr=107 data=140
...
# ------------ FINAL REPORT ------------
# writes=20 reads=40 pass=40 fail=0
# TEST PASSED
```

Address 107 was written twice (81, then 140), and the read returned the latest value.

| Metric | Result |
|---|---|
| Writes observed | 20 |
| Reads observed | 40 |
| Comparisons passed | 40 |
| Comparisons failed | 0 |
| `$finish` time | 1265 ns |

Accesses per block in this run, counted from the transcript:

| Block | Writes | Reads |
|---|---|---|
| `mem_block0` | 3 | 12 |
| `mem_block1` | 4 | 7 |
| `mem_block2` | 8 | 14 |
| `mem_block3` | 5 | 7 |

All four blocks were exercised. This is a manual count from one stimulus set, not functional coverage.

### Waveform

![QuestaSim waveform showing reset and the first two writes](SIMULATION/waveform.png)

The capture covers the first 80 ns: `rst_n` is released at 35 ns, then 150 is written to address 7 and 34 to address 78. Read cycles occur later in the run and are not visible in this capture.

## How to run

From the repository root, in a QuestaSim or ModelSim shell:

```bash
vlib work
vlog -sv testbench/decoder_RAM.sv
vsim -c work.top -do "run -all; quit -f"
```

The DUT, interface, all classes and `module top` are in this single file.

## SystemVerilog concepts used

- Classes, objects, handles and constructors (`new`)
- `local` class methods
- Interface, virtual interface, clocking blocks and modport declarations
- Typed mailboxes for data transfer and completion tokens
- `fork ... join_none` concurrency and `wait`
- `rand` variables with `randomize()`, and `$urandom_range`
- `enum` type and a queue (`written_addr [$]`)
- Case equality (`===`), `$fatal` for failures and timeout
- Transaction-based checking with a reference model and scoreboard

## Current limitations

These are not implemented yet and define the next steps.

- No functional coverage (`covergroup`), code coverage report or assertions.
- No constraint blocks, so corner addresses such as 0, 31, 32 and 127 are not guaranteed.
- Simultaneous `we` and `re` is never driven.
- Back-to-back reads are never driven. `ram_read_monitor` waits one extra clock per read, so it would miss a read on the very next cycle.
- Reset is applied only at the start. The reference model has no handling for reset during traffic.
- `valid` is checked during reads, but not checked to be 0 when the RAM is idle.
