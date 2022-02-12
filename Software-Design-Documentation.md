# Purpose

The purpose of Automated Detection of the 2038 Problem (AD2P) is to develop an automated system that can statically analyze source code and present any apparent time integer overflow issues. Having a system that can work through source code will make it simpler for developers to future-proof their software. It’s imperative for system engineers to actually know that there is an issue. In order to solve a problem, the problem itself needs to be known.

# Project Scope

A command-line interface (CLI) tool to statically analyze source code and output potential time integer overflow issues related to the year 2038 problem. AD2P will investigate for system time calls that may be vulnerable, in addition to dependencies that are vulnerable. An infamous example is MySQL's timestamp, which is susceptible to the 2038 problem.

# Functional Requirements

1. &#x20;The app shall take a file as input.\
   Description: A file can be input as an argument via a CLI.\
   Pre-Condition: AD2P package is installed.\
   Post-Condition:  The file is analyzed.
2. &#x20;The app shall take a directory as input.\
   Description: A directory can be input as an argument via a CLI.\
   Pre-Condition: AD2P package is installed.\
   Post-Condition:  The directory is recursively called and all internal files are analyzed, if valid.
3. &#x20;The app shall output any files that weren't processed.\
   Description: If given a directory and multiple files are being analyzed, any files that are not processed must be stated.\
   Pre-Condition: AD2P is run with an invalid file.\
   Post-Condition: Output contains a reference to the invalid file.
4. &#x20;The app shall output any vulnerabilities detected.\
   Description: When a file is analyzed, any and all vulnerabilities will be stated.\
   Pre-Condition: AD2P is run with a valid file.\
   Post-Condition:  Output is printed to the terminal or to a file if specified in args.
5. &#x20;The app shall output any dependency vulnerabilities detected.\
   Description: When a file is analyzed, any dependencies vulnerable will be stated.\
   Pre-Condition: AD2P is run with a valid file.\
   Post-Condition: Output is printed to the terminal or to a file if specified in args.
6. &#x20;The app shall perform a system check to determine if it's susceptible to the 2038 problem.\
   Description: C program run to check the current system time variable type.\
   Pre-Condition: AD2P package is installed.\
   Post-Condition:  C system time program is run and output is printed to the terminal.

# AD2P System Architecture

The overall architecture for AD2P will be small. It will consist of a simple CLI tool that will take an input of a file or directory (if directory, it will be recursively searched for all files) and analyze all valid files. The output will be printed to the terminal and stored in a log file if in the args of the command.

Python or shell script will be the main hub to receive commands and fetch results from the static analysis. Static analysis will be performed by a Python Parser or Clang, dependent on the language and capabilities/speed of each. Initial tests of Clang seem to be lengthy.

The output of the analysis will be interpreted via Python and output to the terminal.

## AD2P Simple System Architecture Diagram

[AD2P System Architecture | Lucidchart](https://lucid.app/lucidchart/e561c8a8-398b-4799-86e1-6684fcfb7f54/edit?invitationId=inv_dacc2b0e-9539-48eb-bcea-bc6bd1c95193 "AD2P System Architecture | Lucidchart")

![AD2P System Architecture  (1).png](<https://files.nuclino.com/files/460aacec-99a8-4b78-8154-09522e22e9cc/AD2P System Architecture  (1).png>)

# AD2P Use Case Diagram

[AD2P Use Case Diagram | Lucidchart](https://lucid.app/lucidchart/ec309f44-d5c6-47a2-8988-0f4f2e2eb3f2/edit?viewport_loc=110%2C323%2C1647%2C779%2C0_0\&invitationId=inv_f95aad6b-a278-4ca3-961c-618ea437190d "AD2P Use Case Diagram | Lucidchart")

![AD2P Use Case Diagram (1).png](<https://files.nuclino.com/files/e1732eed-d45e-4141-91d3-ba02ef21c3bf/AD2P Use Case Diagram (1).png>)

# AD2P Static Analysis Process Flow

[AD2P Static Code Analysis Flow | Lucidchart](https://lucid.app/lucidchart/1e78f84c-2e47-4270-830e-0e80898a5bbf/edit?invitationId=inv_ca9f7035-041f-48bb-9b15-495df7b71675 "AD2P Static Code Analysis Flow | Lucidchart")

![AD2P Static Code Analysis Flow (1).png](<https://files.nuclino.com/files/d3300786-e9d3-428c-8c03-7ca4e2a7bf6f/AD2P Static Code Analysis Flow (1).png>)

<br>
