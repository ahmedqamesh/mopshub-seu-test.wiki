## Test SetUp
<p align="center"><img src="https://github.com/ahmedqamesh/mopshub-seu-test/assets/8536649/f5bee547-a5f7-460b-9911-b619c961c8ea"></p>

### Shift register for SEU tests
A test logic was implemented to compare the TMR logic with simple logic and to measure the SEU rate. This test logic is made of two shift registers (**3000 bits** in length), where one has no redundancy while the other implements full triplication.
There are three inputs: _shift_data_, _shift_mode_ and _shift_clk_, and two outputs: _shift_simple_ and _shift_TMR_. The signal applied at the data input is shifted through both registers at each rising edge of the clock if the mode is set. Each register stores the current value if the mode is at ‘0’.

## Data Generator ([Arty A7](https://digilent.com/reference/programmable-logic/arty-a7/reference-manual))
The setup uses an ARTY board.with an ARTIX-7 FPGA as control unit (Data Generator). The input/output signals of interest are routed out using an adapter board which can assign the needed data signals from different Pmods into a 14-pin Box connector.

<p align="center"><img width="500" height="300"  src="https://github.com/ahmedqamesh/mopshub-seu-test/assets/8536649/e29c8105-dc88-43f2-8729-41ec533da798"></p>



The Arty A7 has four Pmod connectors are assigned as following:<br>
<div align="center">

| -- | Pmod JA | Pmod JB | Pmod JC | Pmod JD| 
| -- | -- | -- | -- | -- |
| **Pmod Type** | **Standard** | **High-Speed** | **High-Speed** | **Standard**  | 
| **Pin 1** | [**G13**] dout[4]      | [E15] sck_o            | [U12] sclx2      | [D4] dout[0] | 
| **Pin 2** | [**B11**] _shift_mode_ | [E16] io1_i            | [V12] sdas       | [D3] din[0]  | 
| **Pin 3** | [A11] din[4]           | [D15] ss_enc_out[1]    | [V10] sdas_dec   | [F4] din[2]  | 
| **Pin 4** | [**D12**] _shift_TMR_  | [C15]                  | [**V11**] _shift_clk_  | [F3] dout[2] | 
| **Pin 5** | GND  | GND                  | GND | GND |
| **Pin 6** | VCC  | VCC                  | VCC | VCC |
| **Pin 7** | [**D13**] _shift_data_ | [J17] io0_o            | [U14] sdam       | [E2] dout[1] | 
| **Pin 8** | [B18]                  | [J18] ss_enc_out[0]    | [V14]            | [D2] din[1]  | 
| **Pin 9** | [A18] din[5]           | [K15]                  | [T13]            | [H2] din[3]  | 
| **Pin 10** | [**K16**] _shift_simple_ | [J15] ss_enc_out[2] | [U13]            | [G2] dout[3] | 
| **Pin 11** | GND  | GND                  | GND | GND |
| **Pin 12** | VCC  | VCC                  | VCC | VCC |
</div>

### Connection to MOPSHub Board
The 14-pin Box connector is assigned as following:<br>
<div align="center">

 | Signal | MOPSHub.v1/J5 | MOPSHub.v2/J5 | 
| -- | -- | -- | 
 | **_simple_out_** /yellow | [**P15**] AUX1P [**Pin 1**] | [**A14**] IO1 [**Pin 1**]   |
| **_tmr_out_** /brown   | [**P16**] AUX2P [**Pin 3**] | [**D15**] IO3 [**Pin 3**]   |
 | **_shift_data_**/black | [**R16**] AUX1N [**Pin 2**]| [**D17**] IO5   [**Pin 5**] | 
| **_shift_mode_**/white | [**R17**] AUX2N [**Pin 4**]| [**A20**] IO7  [**Pin 7**]  |
 | **_shift_clk_**/blue  | [**P17**] AUX3N [**Pin 6**] | [**D19**] IO9  [**Pin 9**]  | 
</div>

### MOPSHub connector
<p align="center"><img   src="https://github.com/ahmedqamesh/mopshub-seu-test/assets/8536649/61a3b627-dd73-4a31-b604-8c2facde1bb0"></p>

## MOPSHub Measurement Board

About The Board

## Communication 
The distance between the Irradiation area and the control room is a round 50 m. This requires a specific type of communication (JTAG/UART) that can travel this distance. 
### JTAG:
an active (not a passive) USB cable in addition to a jtag repeater  will be needed.