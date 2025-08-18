# RTLBench: A Multi-Dimensional Benchmark Suite for Evaluating LLM-Generated RTL Code

![Evaluation Flow](./LintEval_Overview.png)

---

## 🗂️ Repository Overview

This repository consists of two main components:

- `AutoEval`
  Automated evaluation framework for analyzing RTL code.

- `RTLBench-Benchmark` 
  A comprehensive benchmark suite for assessing code generation capabilities of large language models (LLMs) in RTL design.

---

## 📁 AutoEval Folder Structure

The `AutoEval` directory contains two key submodules:

### 1. `EvalExistBenchmark`

Evaluate the quality of reference RTL code in existing benchmarks.

- **Run Command**:
  ```bash
  python verilatorLint.py
  ```

### 2. `RTLBench`

Use RTLBench-Benchmark to evaluate LLM-generated RTL code.

- **Configuration**:  
  Edit [`api.txt`](./AutoEval/RTLBench/code/api.txt) to set your `API_KEY` and `BaseURL`.

- **Run Command**:
  ```bash
  python main.py
  ```
- **Experimental Results**:
  The experimental results will be stored in the `experiment/model_name/log` folder.
  - `summary_report.txt` file stores the results of the first evaluation.
  - `re_summary_report.txt` file stores the results of Log2BetterRTL post-optimization evaluation.
---

## 🐍 Python Environment

- **Required Version**: Python `3.13.2`

---

## 📦 Dependency Installation

Install project dependencies using the provided [`requirements.txt`](./AutoEval/requirements.txt):

```bash
pip install -r AutoEval/requirements.txt
```

---

## 📬 Contributions

Feel free to open issues or submit pull requests to improve the benchmark suite and evaluation tools.
## RTLBench Benchmark Categories

<div style="overflow-x: auto; width: 100%;">

| Category                      | Description                                                                 | Count | Module Names |
|-------------------------------|-----------------------------------------------------------------------------|-------|--------------|
| **Logic Gates**               | Basic digital logic gates including AND OR NOT etc                          | 8     | [`and_gate_4input`](#) [`and_gate_32bit`](#) [`or_gate`](#) [`or_gate_32bit`](#) [`not_gate`](#) [`nor_gate`](#) [`xor_gate`](#) [`xnor_gate`](#) |
| **Multiplexers**              | Select one of many inputs and forward it to the output                      | 4     | [`mux_2to1`](#) [`mux_2to1_32bit`](#) [`mux_4to1`](#) [`mux_4to1_32bit`](#) |
| **Demultiplexers**            | Route input to one of many outputs                                          | 4     | [`demux_1to4`](#) [`demux_1to8`](#) [`demux_1to16`](#) [`demux_1to4_en`](#) |
| **Encoders**                  | Convert input lines into binary codes                                       | 5     | [`encoder_4to2`](#) [`encoder_8to3`](#) [`dec_to_bcd`](#) [`bin_to_gray_4bit`](#) [`gray_to_bin_8bit`](#) |
| **Decoders**                  | Convert binary codes into output lines                                      | 5     | [`decoder_2to4`](#) [`decoder_2to4_en`](#) [`decoder_3to8`](#) [`decoder_4to16`](#) [`bcd_to_7seg`](#) |
| **Comparators**               | Compare two values and output results                                       | 3     | [`eq_comparator_8bit`](#) [`mag_comparator_8bit`](#) [`bit_comparator`](#) |
| **Flip-Flops**                | Basic memory elements for binary storage                                    | 5     | [`sr_ff`](#) [`d_ff`](#) [`d_ff_en`](#) [`t_ff`](#) [`jk_ff`](#) |
| **Shift Registers**           | Serial or parallel data shifting/storage                                    | 3     | [`siso_shift_reg_4bit`](#) [`piso_shift_reg_4bit`](#) [`pipo_shift_reg_4bit`](#) |
| **Counters**                  | Binary/BCD and up/down counters                                             | 6     | [`up_down_counter_4bit`](#) [`binary_counter_8bit`](#) [`bcd_counter_4bit`](#) [`johnson_counter_4bit`](#) [`gray_counter_4bit`](#) [`ring_counter_16bit`](#) |
| **State Machines**            | FSM designs for pattern detection/control                                   | 4     | [`moore_fsm_101`](#) [`mealy_fsm_101`](#) [`sync_fsm_110`](#) [`async_fsm_11`](#) |
| **Memory Modules**            | SRAM DRAM ROM and FIFO buffers                                              | 7     | [`sram_8x8`](#) [`dram_8x8`](#) [`rom_8x8`](#) [`sync_fifo_8x8`](#) [`async_fifo_8x8`](#) [`dualport_fifo_8x8`](#) [`ring_fifo_8x8`](#) |
| **Arithmetic Units**          | Adders subtractors multipliers dividers                                     | 19    | [`half_adder`](#) [`full_adder`](#) [`cla_adder_16bit`](#) [`pipelined_adder_16bit_4stage`](#) [`half_subtractor`](#) [`full_subtractor`](#) [`data_minus`](#) [`comb_multiplier_4bit`](#) [`array_multiplier_4bit`](#) [`wallace_multiplier_32bit`](#) [`booth_multiplier_16bit`](#) [`multicycle_multiplier_16bit`](#) [`signed_divider_8bit`](#) [`unsigned_divider_8bit`](#) [`restoring_divider_16bit`](#) [`multicycle_divider_16bit`](#) [`sqrt_32bit`](#) [`lcm_8bit`](#) [`mcd_8bit`](#) |
| **Floating Point Units**      | IEEE 754-compliant arithmetic modules                                       | 4     | [`fp_adder_16bit`](#) [`fp_adder_32bit`](#) [`fp_adder_64bit`](#) [`fp_multiplier_32bit`](#) |
| **Communication Interfaces**  | UART SPI and I2C protocol modules                                           | 8     | [`uart_tx_8bit`](#) [`uart_tx_16bit`](#) [`uart_tx_32bit`](#) [`spi_master_8bit`](#) [`spi_master_16bit`](#) [`spi_master_32bit`](#) [`i2c_master_8bit`](#) [`i2c_slave_8bit`](#) |
| **Clock & Reset Modules**     | Clock division/gating and reset sync                                        | 9     | [`div2`](#) [`div3`](#) [`div1_5`](#) [`clock_gating`](#) [`and_clock_gating`](#) [`or_clock_gating`](#) [`reset_1bit`](#) [`reset_8bit`](#) [`async_reset_sync_release`](#) |
| **DSP**                       | FIR FFT CORDIC digital signal processing                                    | 11    | [`fir_lowpass_4tap`](#) [`fir_highpass_4tap`](#) [`fft_8pt_8bit`](#) [`fft_8pt_16bit`](#) [`pipeline_fft_8pt`](#) [`cordic_8bit`](#) [`cordic_16bit`](#) [`pipelined_cordic_16bit`](#) [`ddc_8bit`](#) [`ddc_16bit`](#) [`ddc_32bit`](#) |
| **Error Detection**           | Detecting/correcting transmission errors                                    | 7     | [`hamming_encoder_12bit`](#) [`hamming_decoder_12bit`](#) [`parity_checker_8bit`](#) [`bch_encoder_15_11`](#) [`rs_encoder_15_11`](#) [`crc8`](#) [`crc16`](#) |
| **Sync & Handshake**          | Data transfer between async domains                                         | 4     | [`two_stage_synchronizer`](#) [`cdc_data_transfer_8bit`](#) [`gray_code_synchronizer_4bit`](#) [`handshake`](#) |
| **Miscellaneous**             | Sorting pulse generation etc                                                | 11    | [`tmr_voter_8bit`](#) [`sort_asc_4`](#) [`sort_desc_4`](#) [`sequence_generator`](#) [`edge_detect`](#) [`endian_conver`](#) [`single_pulse_generator`](#) [`risc_alu_8bit`](#) [`watchdog_16bit`](#) [`pipeline_reg_3stage_8bit`](#) [`lfsr_16bit`](#) |
| **Functional Modules**        | Real-world applications: controllers appliances                             | 25    | [`traffic_light`](#) [`simple_taxi_meter`](#) [`subway_ticket_controller`](#) [`elevator_controller_4floor`](#) [`smart_light_controller`](#) [`auto_door_controller`](#) [`water_pump_controller`](#) [`smart_door_lock`](#) [`smart_curtain_controller`](#) [`temp_sensor_interface`](#) [`factory_temp_monitor`](#) [`heart_rate_monitor`](#) [`smoke_detector_controller`](#) [`rice_cooker_controller`](#) [`washing_machine_controller`](#) [`iot_node_controller`](#) [`digital_clock_controller`](#) [`pedometer_controller`](#) [`security_alarm`](#) [`vend_controller`](#) [`assembly_line_controller`](#) [`irrigation_controller`](#) [`parking_lot_manager`](#) [`phone_billing`](#) [`fan_controller`](#) |
| **IO Modules**                | General-purpose I/O modules                                                 | 2     | [`gpio_1bit`](#) [`gpio_8bit`](#) |
| **Arbiters**                  | Manage access to shared resources                                           | 2     | [`fixed_priority_arbiter_4`](#) [`round_robin_arbiter_4`](#) |
| **Converters**                | Convert binary to BCD or Gray code                                          | 1     | [`bin_to_bcd_8bit`](#) |
| **Crypto Modules**            | AES and SHA cryptographic modules                                           | 2     | [`aes_encrypt_128`](#) [`sha256`](#) |
| **AI Accelerators**           | Modules for CNN acceleration                                                | 1     | [`cnn_accelerator`](#) |

</div>
> **Note**: All module names use underscore (`_`) as connector for actual implementation.
