# How to Compile a Basic C File

Hello! This guide will teach you how to compile a basic C file.

## 1. Get the Source File
First, download the `wip.c` file! You can rename your C file to whatever you want.

## 2. Install the Tools
Install the compiler on Debian or its derivatives (like Ubuntu):
```bash
sudo apt install build-essential -y
```

Or on Fedora:
```bash
sudo dnf groupinstall "Development Tools"
```

## 3. Compile the Code
Use the `gcc` command to compile your file:
```bash
gcc /path/to/your/file.c -o /path/to/your/output
```
Whatever path you put for the output will become your runnable executable file!

## 4. Run the Executable
To run your program, use the direct path to the output:
```bash
/path/to/your/output
```
Or, if you are already in the folder where the output file is located, run:
```bash
./output_name
```
