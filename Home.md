Welcome to the acceleratedBDI wiki!

setting up GEM5
//After downloading gem5 from git hub -> https://github.com/vineodd/PIMSim
change directory to GEM5Simulation then change directory to gem5.
in gem5 directory run: " sudo apt install scons protobuf-compiler python-dev zlib1g-dev libprotobuf-dev libgoogle-perftools-dev m4 g++ "

Run: "pip install six" in terminal

Run: "sudo scons build/X86/gem5.opt" in terminal (gem5 will start building will take ~1-2 hours)

Potential error: something that looks like "threadid>=0" change this to "threadid>= (bool) 0"

if you want to run gem5 make sure that compilation is done statically
example -> g++ -o tests/test-progs/pim-hello/hellopim tests/test-progs/pim-hello/pim_test.cpp - static -I./include/ ./util/m5/m5op_x86.s