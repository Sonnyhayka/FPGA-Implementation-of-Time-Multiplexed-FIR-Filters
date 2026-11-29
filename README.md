# FPGA Time-Multiplexed FIR Filter

A 64-tap fixed-point FIR filter in SystemVerilog that shares 4 multiply-accumulate units
across all taps. It takes one sample and gives one output every 16 clocks. The delay line
can be built from normal registers (`SRL_REG=0`) or from SRL16 shift registers (`SRL_REG=1`).

Both versions match the MATLAB fixed-point model exactly on all 4000 test samples.

## Run the simulation

You need Icarus Verilog. Run from the `data` folder, because the testbench reads its
input and expected files from there:

```
cd data
iverilog -g2012 -Wall -s tb_fir -o fir_sim ../src/Vivado/fixed_point_mac.sv ../src/Vivado/fixed_point_output.sv ../src/Vivado/coeff_bram.sv ../src/Vivado/fir_delay_line.sv ../src/Vivado/fir_time_mux_controller.sv ../src/Vivado/fir_time_mux_top.sv ../src/Vivado/tb_fir.sv
vvp ./fir_sim
```

You should see `tb_fir PASS srl0=4000 srl1=4000`. The outputs are written to
`fir_output_srl0.txt` and `fir_output_srl1.txt`.

## MATLAB

These need MATLAB with Fixed-Point Designer.

- `src/matlab/fir_golden_model.m` makes the quantized input, coefficient and expected output files in `data`. Run it before the simulation if you change the data.
- `src/matlab/verify_and_plot.m` checks the simulation outputs and makes the plots in `result`. Run it after the simulation.

## Vivado

From the repo root:

```
vivado -mode batch -nojournal -nolog -source ./src/Vivado/synthesize_variants.tcl
```

This synthesizes both versions for `xc7a35tcpg236-1` at 50 MHz and writes the reports to `result`.
Both meet timing. The SRL version uses 19 flip-flops instead of 790, with the same 4 DSPs and 1 BRAM.

## Layout

- `src/Vivado` RTL, testbench and synthesis script ([more detail](src/Vivado/README.md))
- `src/matlab` golden model and verification script
- `data` input data, test vectors and simulation outputs
- `result` Vivado reports, checkpoints and plots
- `assignment6_utilization.xlsx` utilization of both versions side by side
