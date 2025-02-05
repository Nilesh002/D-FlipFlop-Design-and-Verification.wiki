# D Flip-Flop (DFF) Verification in SystemVerilog

## Overview
This repository contains a SystemVerilog-based testbench for verifying a D Flip-Flop (DFF). The verification environment follows a structured approach, using a class-based methodology similar to UVM. It consists of various components like a **generator, driver, monitor, scoreboard, and an environment** to validate the functionality of the DFF.


## D Flip-Flop Design

### Module Description
The `dff.sv` module is a simple D Flip-Flop with an asynchronous reset. It captures data on the **rising edge** of the clock.

### Code:
```systemverilog
module dff(dff_if vif);
  always @ (posedge vif.clk)
    begin
      if (vif.rst == 1)
        vif.dout <= 0;
      else 
        vif.dout <= vif.din;
    end
endmodule


