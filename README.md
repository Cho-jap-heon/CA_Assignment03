# CA_Assignment03
Assignment: Implement ori Instruction


assign {
    reg_write,
    reg_dst,
    alu_src,
    branch,
    mem_write,
    mem_to_reg,
    alu_op
} = controls;
컨트롤 8비트는 cpu 설정값 묶음 얘내를 켜고 끄기
alu_op	의미
00	add 계열
01	sub 계열
10	R-type이라 funct 봐라  case (funct)가 이거를 구분함
11	OR 해라  # CA_Assignment03
Assignment: Implement the ORI instruction

6'b001101: controls = 8'b1_0_1_0_0_0_11;  001101이 opcode고 맨뒤 11이  메인디코더가 만드는 control signal 
Rtype opcode는 전부 000000 
10	R-type이라 funct 봐라  case (funct)가 이거를 구분함 비긴 케이스로
2'b10: begin               // R-type instruction
                case (funct)           // decode based on function field
                  ....
                endcase

assign {
reg_write,
reg_dst
alu_src,
branch,
mem_write,
mem_to_reg,
alu_op
} = controls;
Control 8-bit: Turns on/off the functionality related to CPU setting values.
alu_op	Meaning
00_add series
01_sub Sub-series
10	Look at the R-type as a function.
11	OR them together


memfile.dat
    ↓
3423000F
    ↓
opcode = 001101
    ↓
main_decoder
    ↓
controls = 1_0_1_0_0_0_11
    ↓
alu_op = 11
    ↓
alu_decoder
    ↓
alu_ctrl = 001
    ↓
ALU performs OR
    ↓
10 | 15 = 15 
