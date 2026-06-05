# Context 

This work focuses on partitioning, a countermeasure strategy against cache-based side-channel attacks. 
It consists of isolating sensitive processes from untrusted ones in the cache memory, in order to prevent their data from conflicting with those of an attacker, which is expected to make cache attacks significantly more difficult, if not impossible.

Wang et al. proposed PLcache [1], a partitioning-based countermeasure. 
However, subsequent work showed that PLcache remains vulnerable to cache attacks [2]. 
To address these limitations, Gaudin et al. [2] introduced a fine-grained cache-locking mechanism. 
This mechanism introduces two instructions to lock and unlock sensitive data in the cache.
To demonstrate the security effectiveness of this locking mechanism, it was simulated on a simple cv32e40p RISC-V core.
Its implementation relies on modifying the cache replacement policy. 
Starting from an LRU policy, an additional state is introduced to mark cache lines as locked, preventing them from being evicted while the lock is active.

The objective of this project is to demonstrate the feasibility of this countermeasure on a more complex processor capable of running an operating system such as Linux, where cache-based attacks can be studied under more realistic conditions. 
The CVA6 processor from the OpenHW Group was selected for this purpose because it is a mature and well-documented RISC-V implementation. 
It features an 8-way set-associative data cache and employs a random replacement policy.




# Overview of the locking mechanism

The main difference between the cv32e40p and the CVA6 lies in the cache replacement policy (RP).
This difference is particularly important because the original locking mechanism, implemented on the cv32e40p, relies on an LRU replacement policy, whereas the CVA6 implements a random replacement policy.
To implement this mechanism on the CVA6, we propose a solution that adds a lock bit to each cache line to indicate that it is in a locked state.

The first challenge is to handle the random replacement policy used in the CVA6 while ensuring that locked cache lines are never selected for eviction.

Another difficulty is the greater architectural complexity of the CVA6, which features a six-stage pipeline and partially out-of-order execution.
Implementing the mechanism therefore requires studying the internal structure of the CVA6, implemented in SystemVerilog, to ensure that the lock request signal propagates correctly through the pipeline alongside the decoded instruction, and that the correct cache line is locked (and unlocked).






## Integration into the cache subsystem

Figure 1 illustrates the modifications made to the CVA6 data cache to integrate the locking mechanism.
A lock (or unlock) request is handled by the control unit, which checks whether the data is present in the cache (cache hit or miss), similarly to a load request.
In the event of a cache miss, the request is forwarded to the miss unit, which reads the data from main memory and stores it in the cache with the lock bit set to 1 (or 0 for an unlock request).
In the event of a cache hit, the control unit checks whether the current value of the lock bit matches the lock (or unlock) request. 
If it does not, the request is forced to go through the miss unit in order to update the lock bit with the requested value.
To handle the lock bit, a lock-handling unit has been added into the miss unit.
![Image 1](FIGs/CACHE.png)



## Lock-handling unit

In order to handle the random Replacement Policy (RP) in the presence of locked cache lines, we add a lock-handling unit to the miss unit.
This unit ensures to select an unlocked way for replacement.
Additionnaly, in the case of a lock request, it checks whether locking is allowed, i.e, if at least one way of the given set will remain unlock after the lock operation.
A schema of the lock-handling unit is shown in the following figure:
![Image 2](FIGs/RND.png)



In the initial design, an LFSR generates 3 random bits used as an index of the way randomly selected for replacement.
In our design, the LFSR is extended to generate 13 random bits ("LFSR_13" in Figure 3): 4 random way indexes + 1 random bit.

The lock-handeling unit first tests if one of the 4 random indexes points to an unlocked way.
For that purpose, 4 multiplexers get the values of the lock bits ("lck_bits") at input, and return the lock bit of their respective random index at the output.
The LZC-4 selects the first index being unlocked.
In case none of them is unlock, the signal "none" equals 1 and selects the output of the LZC-8 units.
The last random bit from LFSR_13 is used to choose between the msb or lsb ways being unlock.


To check if locking is allowed we verify that at least one bit in the lock_bits will remain equal to 0 in case the lock is executed.
If so, the bit "lock_allowed" is set to one.
As shown in the schema, this can be simplified by checking if the LZC-8 units for both lsb and msb returns the same index, in case they do, it means that only one CL line is still unlocked.

At the output of the lock-handeling unit, we have the index of a randomly selected unlocked way ("repl_way"), and whether or not locking is allowed ("lock_allowed").

------------------

The multiplexer output contains the lock bit values of the 4 radomly selected indexes.
The LZC-4 selects the first random index being unlocked.
If none of the 4 indexes is unlocked, an LZC module select the first unlocked index, the choice of msb or lsb direction is selected randomly with the last randon bit from LFSR_13.





At the input we have the state of the locked bits ("lck_bits") of the Cache Lines (CLs) from the selected set.


The 12 first bits are used to generate 4 random way indexes.
The multiplexer output contains the lock bit values of the 4 radomly selected indexes.
The LZC-4 selects the first random index being unlocked.
If none of the 4 indexes is unlocked, an LZC module select the first unlocked index, the choice of msb or lsb direction is selected randomly with the last randon bit from LFSR_13.

To check if the lock is allowed we verify that at least one bit in the N_ways lock_bits is still at 0 in case the lock is done.
If so, the bit "lock_allowed" is set to one.
As shown in the schema, this can be simplified by checking if the LZC-8 units for both lsb and msb returns the same index, in case they do, it means that only one CL line is still unlocked.

At the output, we have the index of the selected index ("repl_way"), and whether or not locking is allowed ("lock_allowed").




# Implementation
In this section, we describe the modification to bring to the CVA6 in order to include the locking mechanism.
It has been implemented and tested on the following CVA6 version: v5.2.0 (cb5c623) from 15 jan 2025

The parts of the CVA6 to modify are highlited in red:
![Image 3](FIGs/CVA6.png)

The decoder is modified to handle a custom instruction: Custom0, to handle the lock and unlock instructions.
They are handled similary to the load instruction, with the addition of a lock request ("lck_req") which is handle in the cache subsystem.

In the cache subsystem, the cache memory is modified to integrate the locking bits, and these lock bits are return aside of the hit signal.
With the initial data cache, if the hit is true, the control unit returns the data value, and the request stops there, while if it is false (cache miss), we go through the miss unit which brings back the requested data from main memory, select a random way and stores it in cache.
In our case, if there is a lock request, going through the miss unit (and then the lock handeling unit) is forced to ensure the lock bit have the corect value, even in case of a cache hit.
The lock bit is stored in cache memory by the miss unit, aside of the cached data and metadata (tag, valid, etc).

Table 1 summarizes the area overhead of the locking mechanism on CVA6, compared to the one on the initial cv32e40p.
![Table 1](FIGs/Table.png)




## List of modified files
	core/cva6.sv
	core/include/ariane_pkg.sv
	core/decoder.sv
	core/load_unit.sv
	
	core/cache_subsystem/wt_dcache.sv
	core/cache_subsystem/wt_dcache_mem.sv
	core/cache_subsystem/wt_dcache_ctrl.sv
	core/cache_subsystem/wt_dcache_missunit.sv
	


## Detail of modifications

### cva6.sv
Add "cache_lck_req" in localparam type dcache_req_i_t:
```verilog
logic [1:0]  cache_lck_req; // line 210
```

### ariane_pkg.sv
Add two type of operations in the list:
```verilog
CACHE_LCK,   // line 327
CACHE_ULCK,  // line 328
```   
    

### decoder.sv
Implement the intruction Custom0 to handle the lock and unlock intructions:
```verilog
// --------------------------------
// Custom
// --------------------------------
riscv::OpcodeCustom0: begin   // line 1072
  instruction_o.fu = LOAD;
  imm_select = IIMM;
  instruction_o.rs1 = instr.itype.rs1;
  instruction_o.rd = instr.itype.rd;
  // LOCK or UNLOCK
  unique case (instr.itype.funct3)
    3'b000: instruction_o.op = ariane_pkg::CACHE_LCK;   //Lock
    3'b001: instruction_o.op = ariane_pkg::CACHE_ULCK;  //Unlock
    default: illegal_instr = 1'b1;
  endcase
  if (CVA6Cfg.RVH) begin
    tinst = {17'b0, instr.itype.funct3, instr.itype.rd, instr.itype.opcode};
    tinst[1] = is_compressed_i ? 1'b0 : 'b1;
  end       
end
```


### load_unit.sv
Handle the "cache_lck_req" signal from "dcache_req_i_t" in case of a lock or unlock request:
```verilog
assign req_port_o.cache_lck_req[0]  =   lsu_ctrl_i.operation inside {ariane_pkg::CACHE_LCK,  ariane_pkg::CACHE_ULCK}; // line 219
assign req_port_o.cache_lck_req[1]  =  (lsu_ctrl_i.operation == ariane_pkg::CACHE_LCK)? '1 : '0;        // line 220
```


### wt_dcache.sv
Add signals for the locking mechanism:
```verilog
logic  [  CVA6Cfg.DCACHE_SET_ASSOC-1:0  ]  wr_lck_bits; // line 87
logic  [  CVA6Cfg.DCACHE_SET_ASSOC-1:0  ]  rd_lck_bits; // line 125

logic  [  NumPorts-1:0  ][  CVA6Cfg.DCACHE_SET_ASSOC-1:0]lock_hit_oh; // line 109
logic  [  NumPorts-1:0  ][  CVA6Cfg.DCACHE_SET_ASSOC-1:0]lock_bits;   // line 110
logic  [  NumPorts-1:0  ][  1:0  ]  lock_req;    // line 111
```


Add ports to cache memory (i_wt_dcache_mem):
```verilog
// read ports
.rd_lck_bits_o  (rd_lck_bits),
// cacheline write port
.wr_lck_bits_i  (wr_lck_bits),
```


Add ports to cache controller (i_wt_dcache_ctrl):
```verilog
// lock interface
.lock_hit_oh_o  (lock_hit_oh[k]), // Gives the index of the way which has a hit
.lock_bits_o    (lock_bits[k]),
.lock_req_o     (lock_req[k])
	
// from cache mem interface
.rd_lck_bits_i  (rd_lck_bits)
```

Add ports to the miss unit (i_wt_dcache_missunit):
```verilog
// lock handling interface
.lock_hit_oh_i    (lock_hit_oh),
.lock_bits_i      (lock_bits),
.lock_req_i       (lock_req),
.lock_allowed_o,
	
// to cache memory interface
.wr_lck_bits_o  (wr_lck_bits),
```
    	
### wt_dcache_mem.sv
Add the lock bit aside of the tag, valid bit and data in cache lines:
```verilog
logic [CVA6Cfg.DCACHE_TAG_WIDTH-1+2:0] vld_tag_rdata[CVA6Cfg.DCACHE_SET_ASSOC-1:0];

assign tag_rdata[i]     = vld_tag_rdata[i][CVA6Cfg.DCACHE_TAG_WIDTH-1:0];
assign rd_vld_bits_o[i] = vld_tag_rdata[i][CVA6Cfg.DCACHE_TAG_WIDTH-1+1];
assign rd_lck_bits_o[i] = vld_tag_rdata[i][CVA6Cfg.DCACHE_TAG_WIDTH-1+2];
```
    	
### wt_dcache_ctrl.sv
Check if there is a hit for both the address and the lock bit state:
```verilog
...
end else if ((|rd_hit_oh_i) && cache_en_i) begin
          // check if we need to update the lock table
          if    (lck_req_q[0]   &&  ((|(rd_lck_bits_i & rd_hit_oh_i)) == ~lck_req_q[1]  )) begin
              state_d = MISS_REQ;  // going throught the miss unit is forced (even with a hit), the miss unit handles the locking logic
          end else begin
...
```


### wt_dcache_missunit.sv
Implement the lock handeling unit as described before. Handle the new lock bit value to write into cache memory.
```verilog
// LOCK Handling UNIT

// generate random cacheline index
lfsr #(
    .LfsrWidth(CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*4 +5),
    .OutWidth (CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*4 +1)
) i_lfsr_inv (
    .clk_i (clk_i),
    .rst_ni(rst_ni),
    .en_i  (update_lfsr),
    .out_o (lfsr_out)
);

// GENRATE RND_OUT
logic [3:0] lzc_4_in;
logic [1:0] lzc_4_out;
logic lzc_4_empty;
for (genvar k = 0; k < 4; k++) begin : assign_lzc_4_in
    assign lzc_4_in[k] = ~lock_bits_i[miss_port_idx][lfsr_out[CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*(4-k)-1:CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*(4-k)-CVA6Cfg.DCACHE_SET_ASSOC_WIDTH]];
end
assign lzc_4_out[0] = (~lzc_4_in[1] || lzc_4_in[2]) && ~lzc_4_in[3];
assign lzc_4_out[1] = ~(lzc_4_in[2] || lzc_4_in[3]);
assign lzc_4_empty = ~(lzc_4_in[0]||lzc_4_in[1]||lzc_4_in[2]||lzc_4_in[3]);  

logic [CVA6Cfg.DCACHE_SET_ASSOC_WIDTH-1:0] rnd_out;
for (genvar k = 0; k < CVA6Cfg.DCACHE_SET_ASSOC_WIDTH; k++) begin : assign_rnd_out
      assign rnd_out[k] = lfsr_out[CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*lzc_4_out+k];
end 


// GENRATE LZC_OUT
logic [CVA6Cfg.DCACHE_SET_ASSOC_WIDTH-1:0] lzc_lsb_out;
logic [CVA6Cfg.DCACHE_SET_ASSOC_WIDTH-1:0] lzc_msb_out;
lzc #(
     .WIDTH(CVA6Cfg.DCACHE_SET_ASSOC),
     .MODE(1'b0)
) lzc_locked_LSB (
    .in_i(~lock_bits_i[miss_port_idx]),
    .cnt_o(lzc_lsb_out)
);
lzc #(
     .WIDTH(CVA6Cfg.DCACHE_SET_ASSOC),
     .MODE(1'b1)
) lzc_locked_MSB (
    .in_i(~lock_bits_i[miss_port_idx]),
    .cnt_o(lzc_msb_out)
);
logic [CVA6Cfg.DCACHE_SET_ASSOC_WIDTH-1:0] lzc_out;
assign lzc_out  = (lfsr_out[CVA6Cfg.DCACHE_SET_ASSOC_WIDTH*4]) ? lzc_lsb_out : CVA6Cfg.DCACHE_SET_ASSOC-1-lzc_msb_out;


// SELECT RND_OUT or LZC_OUT
logic [CVA6Cfg.DCACHE_SET_ASSOC_WIDTH-1:0] rnd_ulck_way;
assign rnd_ulck_way = (lzc_4_empty)? lzc_out : rnd_out;


// CHECK IF THERE IS A HIT
logic is_miss;
lzc #(
     .WIDTH(CVA6Cfg.DCACHE_SET_ASSOC),
     .MODE(1'b0)
) lzc_rd_hit (
    .in_i(lock_hit_oh_i[miss_port_idx]),
    .cnt_o(hit_way),
    .empty_o(is_miss)
);

// SELECT HIT_WAY or RND_ULCK_WAY
assign repl_way  =  (~is_miss)? hit_way: (all_ways_valid) ? rnd_ulck_way : inv_way;


// CHECK IF LOCK IS ALLOWED AT REPL_WAY
logic [CVA6Cfg.DCACHE_SET_ASSOC-1:0] lcked_bits_after_lck;
assign lcked_bits_after_lck = ~(lock_bits_i[miss_port_idx][CVA6Cfg.DCACHE_SET_ASSOC-1:0] | (1<<repl_way))   ;
logic lock_allowed;
assign lock_allowed = (|lcked_bits_after_lck)   ;  


assign lock_allowed_o = lock_allowed;

// writes to cache memory
assign wr_lck_bits_o = (flush_en) ? '0 : (inv_vld) ? '0 : (~cl_write_en)         ? '0 : 
							    (~mshr_q.lck_req[0])   ?  mshr_q.lck_bits : 
							    (~mshr_q.lck_req[1])   ?  mshr_q.lck_bits & dcache_way_bin2oh_inv(mshr_q.repl_way) : 
							    (mshr_q.lck_allowed)   ?  mshr_q.lck_bits | dcache_way_bin2oh(mshr_q.repl_way)     : 
							                              mshr_q.lck_bits;
```


# Using lock / unlock instructions
The lock and unlock intructions can be used from C code by including the following intructions:
- Lock:   ".insn i 0x0b, 0, x0, t5, 0\n"
- Unlock: ".insn i 0x0b, 1, x0, t5, 0\n"

```c
void lock_table(int* table_address, int length){
  for (int i = 0; i < length; ++i){
    __asm__ volatile (
			"add t5, %[addr1], %[i]\n"
			".insn i 0x0b, 0, x0, t5, 0\n"
			: //output
			: [i] "r" (i), [addr1] "r" (table_address)//input: address of the table to lock
			: "t5"); //cloberred registers
	}	}
```

# Future questions
- How to handle lock not allowed?
- What priviledge level needed to use these instructions?

An interesting way to handle these questions would be to let the OS handle the lock and unlock instruction instead of a process directly.
The OS would include additionnal system calls. A trusted process needing security can call these system call to ask the OS to lock a table (e.g. an S-Box).
This would allow the OS to unlock the cache lines locked by a process in case this process is killed before unlocking its locked cache lines.
Therefore, only a process running in kernel mode can be allowed to use the lock and unlock instructions.
The system call returns a value 0 in case the lock has always been allowed, 1 otherwise.


# Acknoledgement
This work was realized at the Lab-STICC laboratory (team ARCAD), Lorient, France.
It was founded by a follow-up action from CominLabs after the SCRATCHS project (https://project.inria.fr/scratchs/).

# References:
- [1]   Z. Wang et al., “New cache designs for thwarting software cache-based side channel attacks,” in Proc. International Symposium on Computer Architecture (ISCA), 2007.
      https://dl.acm.org/doi/pdf/10.1145/1250662.1250723
- [2]   N. Gaudin et al., “Work in progress: Thwarting timing attacks in micro-controllers using fine grained hardware protections,” in Proc. IEEE European Symposium on Security and Privacy Workshops (EuroS&PW), 2023.
      https://hal.science/hal-04155139/document
