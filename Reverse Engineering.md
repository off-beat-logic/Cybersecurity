# Reverse Engineering 

* The downloaded file would probably be an ELF executable
* Give execution permission, chmod +x filename
* Run the file, ./filename
* May or maynot give flag straightaway

## Using online decompilers

* Probably would be a C program, analyse that to get the flag

## Using IDA Free

* Once the file is open in IDA-View, press spacebar

## Input Sanitisation

* picoCTF 2025 - Flag hunters challenge teaches about the necessity of sanitising the user input before feeding it to the program.
* Input sanitisation means cleaning or filtering user input. Can be of two types:
	* Blacklist sanitising: Give a list of known malicious inputs to compare with, so that if the user enters any of them, it doesn't get fed to the program. Not a safe approach as attackers can bypass this.
	* Whitelist sainitising: Give a list of valid inputs that user can enter. Anything else will be considered invalid. Hence this is a safer approach.

# Usage: IDA

* fn + shift + f12 - view strings
* Edit -> Patch program -> Assemble: to edit the assembly
* Edit -> Patch program -> Apply patches to input file: to save edited changes
* fn + f5: To decompile a given segment
