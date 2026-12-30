`timescale 1ns/1ns
// ADDR[6:5] selects the memory block, ADDR[4:0] selects the location in that block
// 8 bit data, active low asynchronous reset
module decoder_based_RAM(clk,rst_n,we,re,addr,wr_data,rd_data,valid);

	input logic clk,rst_n,we,re;
	input logic [6:0]addr;
	input logic [7:0]wr_data;
	output reg [7:0]rd_data;
	output reg valid;

	wire [3:0] cs;
	wire [4:0] word_addr;

	// 4 memory blocks
	reg [7:0] mem_block0 [0:31];
	reg [7:0] mem_block1 [0:31];
	reg [7:0] mem_block2 [0:31];
	reg [7:0] mem_block3 [0:31];
	integer i;

	// decoder
	assign cs[0]=(addr[6:5]==2'b00);
	assign cs[1]=(addr[6:5]==2'b01);
	assign cs[2]=(addr[6:5]==2'b10);
	assign cs[3]=(addr[6:5]==2'b11);
	assign word_addr=addr[4:0];

	// reset and write
	always @(posedge clk or negedge rst_n) begin
		if(!rst_n) begin
			for(i=0;i<32;i=i+1) begin
				mem_block0[i]<=0;
				mem_block1[i]<=0;
				mem_block2[i]<=0;
				mem_block3[i]<=0;
			end
		end
		else if(we) begin
			case(cs)
				4'b0001: mem_block0[word_addr]<=wr_data;
				4'b0010: mem_block1[word_addr]<=wr_data;
				4'b0100: mem_block2[word_addr]<=wr_data;
				4'b1000: mem_block3[word_addr]<=wr_data;
			endcase
		end
	end

	// read
	always @(posedge clk or negedge rst_n) begin
		if(!rst_n) begin
			rd_data<=0;
			valid<=0;
		end
		else if(re) begin
			valid<=1;
			case(cs)
				4'b0001: rd_data<=mem_block0[word_addr];
				4'b0010: rd_data<=mem_block1[word_addr];
				4'b0100: rd_data<=mem_block2[word_addr];
				4'b1000: rd_data<=mem_block3[word_addr];
			endcase
		end
		else
			valid<=0;
	end
endmodule
interface ram_if(input logic clk);
	logic rst_n,we,re;
	logic [6:0] addr;
	logic [7:0] wr_data;
	logic valid;
	logic [7:0] rd_data;

	// clocking block for write driver
	clocking wr_cb @(posedge clk);
		default input #1 output #1;
		output we;
		output wr_data;
		output addr;
	endclocking

	// clocking block for read driver
	clocking rd_cb @(posedge clk);
		default input #1 output #1;
		output re;
		output addr;
		input rd_data;
		input valid;
	endclocking

	// clocking block for monitors
	clocking mon_cb @(posedge clk);
		default input #1;
		input we;
		input re;
		input addr;
		input wr_data;
		input rd_data;
		input valid;
	endclocking

	// modports (write driver also handles reset)
	modport WRITE_DRV(clocking wr_cb, input clk, output rst_n, we, re, addr, wr_data);
	modport READ_DRV(clocking rd_cb, input clk);
	modport WR_MON(clocking mon_cb, input clk);
	modport RD_MON(clocking mon_cb, input clk);
endinterface
// TRANSACTION
class transaction;
	typedef enum {WRITE, READ} op_t;
	op_t op;
	rand logic [6:0] addr;
	rand logic [7:0] wr_data;
	logic [7:0] rd_data;
	logic valid;

	function void print(string tag);
		$display("%s t=%0t op=%s addr=%0d wr_data=%0d rd_data=%0d valid=%b",
			tag, $time, (op==WRITE) ? "WRITE" : "READ", addr, wr_data, rd_data, valid);
	endfunction
endclass

// GENERATOR
class ram_generator;
	mailbox #(transaction) wr_mbx;
	mailbox #(transaction) rd_mbx;
	mailbox #(bit) wr_done_mbx;
	int unsigned num_writes;
	int unsigned num_reads;
	logic [6:0] written_addr [$];

	function new(mailbox #(transaction) wr_mbx,
	             mailbox #(transaction) rd_mbx,
	             mailbox #(bit) wr_done_mbx,
	             int unsigned num_writes,
	             int unsigned num_reads);
		this.wr_mbx=wr_mbx;
		this.rd_mbx=rd_mbx;
		this.wr_done_mbx=wr_done_mbx;
		this.num_writes=num_writes;
		this.num_reads=num_reads;
	endfunction

	local task send_write();
		transaction txn;
		txn=new();
		if(!txn.randomize()) $fatal(1,"Write randomization failed");
		txn.op=transaction::WRITE;
		written_addr.push_back(txn.addr);
		txn.print("[GEN-WR]");
		wr_mbx.put(txn);
	endtask

	local task wait_writes_done(input int unsigned n);
		bit tok;
		repeat(n) wr_done_mbx.get(tok);
	endtask

	local task send_read(input logic [6:0] addr);
		transaction txn;
		txn=new();
		txn.op=transaction::READ;
		txn.addr=addr;
		txn.print("[GEN-RD]");
		rd_mbx.put(txn);
	endtask

	task run();
		// phase 1: random writes
		for(int i=0;i<num_writes;i++)
			send_write();
		wait_writes_done(num_writes);

		// phase 2: read back written addresses
		for(int i=0;i<num_reads;i++)
			send_read(written_addr[i % written_addr.size()]);

		// phase 3: reads from random addresses
		for(int i=0;i<num_reads;i++)
			send_read($urandom_range(127,0));
	endtask
endclass

// WRITE DRIVER
class ram_write_driver;
	virtual ram_if vif;
	mailbox #(transaction) wr_mbx;
	mailbox #(bit) wr_done_mbx;
	int unsigned txn_count;

	function new(virtual ram_if vif,
	             mailbox #(transaction) wr_mbx,
	             mailbox #(bit) wr_done_mbx);
		this.vif=vif;
		this.wr_mbx=wr_mbx;
		this.wr_done_mbx=wr_done_mbx;
	endfunction

	task reset(int cycles=4);
		$display("applying reset");
		vif.rst_n<=1'b0;
		vif.we<=1'b0;
		vif.re<=1'b0;
		vif.addr<=7'h00;
		vif.wr_data<=8'h00;
		repeat(cycles) @(vif.wr_cb);
		vif.rst_n<=1'b1;
		$display("reset completed");
	endtask

	task drive(transaction txn);
		@(vif.wr_cb);
		vif.wr_cb.we<=1'b1;
		vif.wr_cb.addr<=txn.addr;
		vif.wr_cb.wr_data<=txn.wr_data;
		@(vif.wr_cb);
		vif.wr_cb.we<=1'b0;
		vif.wr_cb.addr<=7'h00;
		vif.wr_cb.wr_data<=8'h00;
	endtask

	task run();
		transaction txn;
		forever begin
			wr_mbx.get(txn);
			drive(txn);
			txn_count++;
			wr_done_mbx.put(1'b1);
		end
	endtask
endclass

// READ DRIVER
class ram_read_driver;
	virtual ram_if vif;
	mailbox #(transaction) rd_mbx;
	int unsigned txn_count;

	function new(virtual ram_if vif, mailbox #(transaction) rd_mbx);
		this.vif=vif;
		this.rd_mbx=rd_mbx;
	endfunction

	task drive(transaction txn);
		@(vif.rd_cb);
		vif.rd_cb.re<=1'b1;
		vif.rd_cb.addr<=txn.addr;
		@(vif.rd_cb);
		vif.rd_cb.re<=1'b0;
		vif.rd_cb.addr<=7'h00;
	endtask

	task run();
		transaction txn;
		forever begin
			rd_mbx.get(txn);
			drive(txn);
			txn_count++;
		end
	endtask
endclass

// WRITE MONITOR
class write_monitor;
	virtual ram_if vif;
	mailbox #(transaction) sb_wr_mbx;
	mailbox #(transaction) rm_wr_mbx;
	int unsigned observed_count;

	function new(virtual ram_if vif,
	             mailbox #(transaction) sb_wr_mbx,
	             mailbox #(transaction) rm_wr_mbx);
		this.vif=vif;
		this.sb_wr_mbx=sb_wr_mbx;
		this.rm_wr_mbx=rm_wr_mbx;
	endfunction

	task run();
		transaction txn;
		$display("WR_MON started");
		forever begin
			@(vif.mon_cb);
			if(vif.mon_cb.we===1'b1) begin
				txn=new();
				txn.op=transaction::WRITE;
				txn.addr=vif.mon_cb.addr;
				txn.wr_data=vif.mon_cb.wr_data;
				observed_count++;
				txn.print("[WR_MON]");
				sb_wr_mbx.put(txn);
				rm_wr_mbx.put(txn);
			end
		end
	endtask
endclass

// READ MONITOR
class ram_read_monitor;
	virtual ram_if vif;
	mailbox #(transaction) sb_rd_mbx;
	mailbox #(transaction) rm_rd_mbx;
	int unsigned observed_count;

	function new(virtual ram_if vif,
	             mailbox #(transaction) sb_rd_mbx,
	             mailbox #(transaction) rm_rd_mbx);
		this.vif=vif;
		this.sb_rd_mbx=sb_rd_mbx;
		this.rm_rd_mbx=rm_rd_mbx;
	endfunction

	task run();
		transaction txn, req;
		forever begin
			@(vif.mon_cb);
			if(vif.mon_cb.re===1'b1) begin
				txn=new();
				txn.op=transaction::READ;
				txn.addr=vif.mon_cb.addr;
				@(vif.mon_cb);          // data comes one clock later
				txn.rd_data=vif.mon_cb.rd_data;
				txn.valid=vif.mon_cb.valid;
				observed_count++;
				txn.print("[RD_MON]");
				req=new();              // separate copy for reference model
				req.op=transaction::READ;
				req.addr=txn.addr;
				sb_rd_mbx.put(txn);
				rm_rd_mbx.put(req);
			end
		end
	endtask
endclass

// REFERENCE MODEL
class ram_ref_model;
	logic [7:0] mem [0:127];
	mailbox #(transaction) rm_wr_mbx;
	mailbox #(transaction) rm_rd_mbx;
	mailbox #(transaction) sb_exp_mbx;
	int unsigned wr_processed;
	int unsigned rd_processed;

	function new(mailbox #(transaction) rm_wr_mbx,
	             mailbox #(transaction) rm_rd_mbx,
	             mailbox #(transaction) sb_exp_mbx);
		this.rm_wr_mbx=rm_wr_mbx;
		this.rm_rd_mbx=rm_rd_mbx;
		this.sb_exp_mbx=sb_exp_mbx;
		foreach(mem[i]) mem[i]=8'h00;   // same as DUT after reset
	endfunction

	task run_writes();
		transaction txn;
		$display("REFERENCE MODEL WRITE STARTED");
		forever begin
			rm_wr_mbx.get(txn);
			mem[txn.addr]=txn.wr_data;
			wr_processed++;
			$display("[RM] WRITE ADDRESS=%0d DATA=%0d BLOCK=%0d",txn.addr,txn.wr_data,txn.addr[6:5]);
		end
	endtask

	task run_reads();
		transaction txn;
		$display("RM READ TASK STARTED");
		forever begin
			rm_rd_mbx.get(txn);
			txn.rd_data=mem[txn.addr];
			txn.valid=1'b1;
			rd_processed++;
			sb_exp_mbx.put(txn);
		end
	endtask
endclass

// SCOREBOARD
class ram_scoreboard;
	mailbox #(transaction) sb_rd_mbx;
	mailbox #(transaction) sb_wr_mbx;
	mailbox #(transaction) sb_exp_mbx;
	int unsigned pass_count;
	int unsigned fail_count;
	int unsigned wr_count;

	function new(mailbox #(transaction) sb_rd_mbx,
	             mailbox #(transaction) sb_wr_mbx,
	             mailbox #(transaction) sb_exp_mbx);
		this.sb_rd_mbx=sb_rd_mbx;
		this.sb_wr_mbx=sb_wr_mbx;
		this.sb_exp_mbx=sb_exp_mbx;
	endfunction

	task run_writes();
		transaction txn;
		forever begin
			sb_wr_mbx.get(txn);
			wr_count++;
		end
	endtask

	task run_check();
		transaction actual, expected;
		$display("scoreboard started");
		forever begin
			sb_rd_mbx.get(actual);
			sb_exp_mbx.get(expected);
			check(actual,expected);
		end
	endtask

	function void check(transaction actual, transaction expected);
		if(actual.addr===expected.addr && actual.rd_data===expected.rd_data
		   && actual.valid===expected.valid) begin
			pass_count++;
			$display("[SB] PASS addr=%0d data=%0d",actual.addr,actual.rd_data);
		end
		else begin
			fail_count++;
			$display("[SB] FAIL addr exp=%0d got=%0d, data exp=%0d got=%0d, valid exp=%b got=%b",
				expected.addr,actual.addr,expected.rd_data,actual.rd_data,expected.valid,actual.valid);
		end
	endfunction
endclass
class ram_environment;
	virtual ram_if vif;
	int unsigned num_writes;
	int unsigned num_reads;

	mailbox #(transaction) wr_mbx, rd_mbx;
	mailbox #(bit) wr_done_mbx;
	mailbox #(transaction) sb_wr_mbx, rm_wr_mbx;
	mailbox #(transaction) sb_rd_mbx, rm_rd_mbx;
	mailbox #(transaction) sb_exp_mbx;

	ram_generator    gen;
	ram_write_driver wr_drv;
	ram_read_driver  rd_drv;
	write_monitor    wr_mon;
	ram_read_monitor rd_mon;
	ram_ref_model    rm;
	ram_scoreboard   sb;

	function new(virtual ram_if vif, int unsigned num_writes, int unsigned num_reads);
		this.vif=vif;
		this.num_writes=num_writes;
		this.num_reads=num_reads;
	endfunction

	function void build();
		wr_mbx=new();
		rd_mbx=new();
		wr_done_mbx=new();
		sb_wr_mbx=new();
		rm_wr_mbx=new();
		sb_rd_mbx=new();
		rm_rd_mbx=new();
		sb_exp_mbx=new();

		gen    = new(wr_mbx, rd_mbx, wr_done_mbx, num_writes, num_reads);
		wr_drv = new(vif, wr_mbx, wr_done_mbx);
		rd_drv = new(vif, rd_mbx);
		wr_mon = new(vif, sb_wr_mbx, rm_wr_mbx);
		rd_mon = new(vif, sb_rd_mbx, rm_rd_mbx);
		rm     = new(rm_wr_mbx, rm_rd_mbx, sb_exp_mbx);
		sb     = new(sb_rd_mbx, sb_wr_mbx, sb_exp_mbx);
	endfunction

	task run();
		wr_drv.reset();

		fork
			wr_drv.run();
			rd_drv.run();
			wr_mon.run();
			rd_mon.run();
			rm.run_writes();
			rm.run_reads();
			sb.run_writes();
			sb.run_check();
		join_none

		gen.run();

		// phase 2 + phase 3 = 2*num_reads results
		wait(sb.pass_count + sb.fail_count == 2*num_reads);
		repeat(2) @(vif.mon_cb);
		report();
	endtask

	function void report();
		$display("------------ FINAL REPORT ------------");
		$display("writes=%0d reads=%0d pass=%0d fail=%0d",
			sb.wr_count, rd_mon.observed_count, sb.pass_count, sb.fail_count);
		if(sb.fail_count==0 && sb.wr_count==num_writes) $display("TEST PASSED");
		else $display("TEST FAILED");
	endfunction
endclass
class ram_test;
	ram_environment env;

	function new(virtual ram_if vif);
		env=new(vif, 20, 20);   // 20 writes, 20 reads per read phase
	endfunction

	task run();
		env.build();
		env.run();
	endtask
endclass

module top;
	logic clk=0;
	always #5 clk=~clk;

	ram_if intf(clk);

	decoder_based_RAM dut(
		.clk(clk), .rst_n(intf.rst_n), .we(intf.we), .re(intf.re),
		.addr(intf.addr), .wr_data(intf.wr_data),
		.rd_data(intf.rd_data), .valid(intf.valid));

	ram_test test;

	initial begin
		test=new(intf);
		test.run();
		$finish;
	end

	// timeout so that a hang does not run forever
	initial begin
		#100000;
		$fatal(1,"TIMEOUT");
	end
endmodule
