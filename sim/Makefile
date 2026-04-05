#Creator ThanhVuong

TB_NAME   ?= fifo_tb 
VERBOSITY ?=UVM_HIGH
TESTNAME  ?=base_test
WIDTH     ?=32
DEPTH     ?=32
build:
	vlib work
	vmap work work
	vlog -sv -O0 +acc=rn +define+WIDTH=$(WIDTH) +define+DEPTH=$(DEPTH) -f compile.f | tee compile.log 

run:
	vsim -l $(TESTNAME).log -assertdebug -c $(TB_NAME) +UVM_TESTNAME=$(TESTNAME) \
    +UVM_VERBOSITY=$(VERBOSITY) \
	-do "log -r /*; run -all;"

#Wave and access full signal	
run_wave:
	vsim  -debugDB -l $(TESTNAME).log -voptargs=+acc -assertdebug \
	-wlf $(TESTNAME).wlf \
	-c $(TB_NAME) -do "log -r /$(TB_NAME)/**; run -all;"	

exec_wave:
	vsim -i

clean:
	rm -rf work
	rm -rf vsim.dbg
	rm -rf *.ini
	rm -rf *.log
	rm -rf *.wlf
	rm -rf transcript

