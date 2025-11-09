Project Name:
Project Tetrix: Binary Artifact Analysis and Reverse Engineering of an Executable File

Project Objective:
To conduct a static analysis of the executable file TetrixFinal.exe with the goal of identifying hidden functionalities, string artifacts, potential attack vectors, as well as discovering Indicators of Compromise (IOCs) and concealed messages.

Project Description:
As part of this project, I performed a comprehensive static analysis of the binary file TetrixFinal.exe, which was initially disguised as an archive (TetrixFinal.exe=1741991807073.zip). The project was executed within a Kali Linux environment using both standard command-line tools and reverse engineering methodologies.

Key Stages of Work:

Initial Inspection: The original file was identified as a Windows executable (PE format), confirmed by the presence of characteristic sections (.text, .data, .rsrc, .idata, etc.).

Content Extraction: The file was successfully unpacked as a ZIP archive, which revealed additional macOS metadata (the __MACOSX directory), suggesting cross-platform source code or build processes.

Static String Analysis: Using the strings utility, I performed a search for readable strings within the binary code. This led to the discovery of critical artifacts, including references to algorithms (PATHFINDING_ALGORITHM_ASTAR) and, most importantly, a unique string identifier: THM{GAME_MASTER_HACKER}.
