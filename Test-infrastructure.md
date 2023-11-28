

|  **Tests**  |  |  | 
|  --- |  --- |  --- | 
| GTest | <ul><li>Unittest

</li><li>Integration tests

</li><li>Using GTests for TCL interpreter classes.

</li></ul> | <ul><li>Identify files that can be unit-tested.

</li><li>How do we bootstrap the GUI ?

<ul><li>To 

</li></ul></li></ul> | 
| TCL | <ul><li>Integration tests

</li></ul> | <ul><li>Missing test harnesses,

<ul><li>TCL commands equivalent of GUI user actions.

</li></ul></li></ul> | 
| TCL journal logs replay |  | <ul><li>Missing TCL commands for user interactions with each GUI screen.

</li><li>What we need to capture from GUI interactions?

</li><li>Every GUI action needs to be piped into journal logs.

</li></ul> | 
| User interaction testing (without the knowledge of code) |  |  | 
|  |  |  | 

We can write tcl test just to target a sub-gui,

[FOEDAG/projnavigator_main.cpp at main · os-fpga/FOEDAG (github.com)](https://github.com/os-fpga/FOEDAG/blob/main/src/ProjNavigator/Test/projnavigator_main.cpp)

We can instantiate [FOEDAG/newfilemodel.h at main · os-fpga/FOEDAG (github.com)](https://github.com/os-fpga/FOEDAG/blob/main/src/NewFile/newfilemodel.h) and test createNewFile for e.g.. (Totally different topic of tests: Missing tcl commands to execute)

We can verify if a signal was emitted [FOEDAG/new_file_dialog.cpp at main · os-fpga/FOEDAG (github.com)](https://github.com/os-fpga/FOEDAG/blob/main/src/NewFile/new_file_dialog.cpp#L15)

 **Notes:** 

Why this pattern? 


* C code to TCL code to C code?





*****

[[category.storage-team]] 
[[category.confluence]] 
