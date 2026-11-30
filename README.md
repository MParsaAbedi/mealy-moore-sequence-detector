# Mealy and Moore Sequence Detectors

A SystemVerilog design project comparing two machines that recognize the serial bit pattern `10110`.

| Design | Output timing |
| --- | --- |
| Mealy | The output depends on the current state and current input bit |
| Moore | The output is asserted in a dedicated state after a clock edge |

The implementation includes overlapping transitions for subsequent occurrences of the pattern, asynchronous reset and waveform-oriented testbenches. The comparison makes the difference in detection timing visible under the same input stream.
