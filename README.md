AXI4 Full Burst RAM Slave

**Design and Verification of an AXI4 Full Burst RAM Slave Using Verilog and Vivado**

An educational, modular AXI4 Full memory-mapped slave backed by a 1 KiB RAM. The project separates the five AXI channels into individual Verilog modules and includes a self-checking Vivado testbench.

## Architecture

```mermaid
flowchart LR
    M[AXI4 Manager]

    subgraph TOP[axi4_full_ram_slave — top module]
        AW[axi4_aw_channel]
        W[axi4_w_channel]
        AR[axi4_ar_channel]
        CTRL[AXI burst controller]
        RAM[(1 KiB RAM<br/>256 x 32-bit words)]
        B[axi4_b_channel]
        R[axi4_r_channel]

        AW --> CTRL
        W --> CTRL
        AR --> CTRL
        CTRL <--> RAM
        CTRL --> B
        CTRL --> R
    end

    M -->|AW: write address| AW
    M -->|W: write data| W
    B -->|B: write response| M
    M -->|AR: read address| AR
    R -->|R: read data| M

    TB[tb_axi4_full_ram_slave] -. drives and checks .-> TOP
```

The AW and W channels handshake independently. The top module combines their buffered information to perform writes and generate B responses. The AR channel feeds the read controller, which fetches RAM data and sends R beats through a response buffer. Read and write paths can operate concurrently.

## Project files

| File | Module | Purpose |
|---|---|---|
| `axi4_aw_channel.v` | `axi4_aw_channel` | Buffers write address and burst attributes. |
| `axi4_w_channel.v` | `axi4_w_channel` | Buffers write data, byte strobes, and `WLAST`. |
| `axi4_b_channel.v` | `axi4_b_channel` | Holds the write response until `BREADY`. |
| `axi4_ar_channel.v` | `axi4_ar_channel` | Buffers read address and burst attributes. |
| `axi4_r_channel.v` | `axi4_r_channel` | Holds read data until `RREADY`. |
| `axi4_full_ram_slave.v` | `axi4_full_ram_slave` | Top module, burst control, and RAM. |
| `tb_axi4_full_ram_slave.v` | `tb_axi4_full_ram_slave` | Self-checking simulation testbench. |

## Features

- AXI4 Full five-channel structure: AW, W, B, AR, and R.
- 32-bit data bus and 4-bit transaction IDs.
- FIXED bursts up to 16 beats, INCR bursts up to 256 beats, and WRAP bursts of 2, 4, 8, or 16 beats.
- Byte writes using `WSTRB`.
- `WLAST` and `RLAST` handling.
- `OKAY`, `SLVERR`, and `DECERR` responses.
- One outstanding read and one outstanding write at a time; both directions can be active concurrently.
- Backpressure tests for B and R channels.

## Vivado setup

1. Create a Vivado RTL project and select the FPGA part or board.
2. Add the six design files (`axi4_aw_channel.v` through `axi4_full_ram_slave.v`) as **Design Sources**.
3. Set `axi4_full_ram_slave` as the design top.
4. Add `tb_axi4_full_ram_slave.v` as a **Simulation Source**.
5. Set `tb_axi4_full_ram_slave` as the simulation top.
6. Run **Run Simulation → Run Behavioral Simulation**, then choose **Run All**.

The testbench prints `PASS: AXI4 Full RAM slave tests completed` when all checks finish. No XDC constraints are needed for behavioral simulation.

## Testbench scenarios

- Four-beat INCR write followed by readback.
- Partial-byte write followed by readback.
- FIXED burst and legal WRAP burst behavior.
- B and R response stability while the manager applies backpressure.
- `DECERR` for an address outside the 1 KiB RAM.
- `SLVERR` for an INCR burst crossing a 4 KiB boundary.

## Design scope

The RAM covers byte addresses `0x00000000` through `0x000003FF`. Transfers are aligned, full-width 32-bit accesses (`AxSIZE = 2`). Cache, protection, QoS, and region fields are present but ignored. Exclusive accesses, unaligned or narrow transfers, USER sideband signals, multiple outstanding transactions per direction, and out-of-order completion are not implemented.

## Response codes

| Code | Meaning in this project |
|---|---|
| `2'b00` — `OKAY` | Supported transfer completed. |
| `2'b10` — `SLVERR` | Unsupported transfer attribute or invalid burst condition. |
| `2'b11` — `DECERR` | Address is outside the implemented RAM. |
##simulation waveform
![AXI simulation waveform](AXI_waveform.png)
##simulation waveform
![AXI simulation waveform](AXI_waveform1.png)
##simulation waveform
![AXI simulation waveform](AXI_waveform2.png)
