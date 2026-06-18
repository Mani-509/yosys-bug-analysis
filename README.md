# Yosys Bug Analysis: Issue #5957

## Overview

This project analyzes Yosys Issue #5957, where the synthesis pass `opt_muxtree` incorrectly optimizes a ternary expression and produces a non-equivalent synthesized netlist.

## Original RTL

```verilog
module top(input in_1, input in_4, output reg out);
  always @* begin
    out = in_1 ? in_4 : 1'b0;

    case (in_4)
      1'b0: out = out;
      1'b1: out = out;
    endcase
  end
endmodule
```

## Expected Behavior

The case statement only performs self-assignments and should not modify the value of `out`.

Equivalent logic:

```verilog
assign out = in_1 & in_4;
```

Truth Table:

| in_1 | in_4 | out |
| ---- | ---- | --- |
| 0    | 0    | 0   |
| 0    | 1    | 0   |
| 1    | 0    | 0   |
| 1    | 1    | 1   |

## Synthesized Output

Yosys generated:

```verilog
assign out = in_1;
```

This incorrectly removes the dependency on `in_4`.

## Root Cause

The optimization pass `opt_muxtree` assumes that the selector value can be propagated into a mux branch, but it fails to handle reconvergent connections where the same mux output feeds multiple branches.

## Impact

For:

in_1 = 1
in_4 = 0

Expected Output: 0

Synthesized Output: 1

Therefore synthesis is not equivalent to the RTL.

## Lessons Learned

* Importance of RTL equivalence
* Synthesis optimization pitfalls
* Debugging Yosys passes
* Reading RTLIL intermediate representation
