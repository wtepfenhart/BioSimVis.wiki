# Conveting MPEG Videos into Images

This procedure explains the steps to covert a MPEG file into multiple images using Python utilities ffmpeg.

## What is FFMPEG?

ffmpy3 is a Python wrapper for FFmpeg, originally forked from the ffmpy project. It compiles FFmpeg command line from provided arguments and their respective options and executes it using Python’s sub-process.

ffmpy3 resembles the command line approach FFmpeg uses. It can read from an arbitrary number of input “files” (regular files, pipes, network streams, grabbing devices, etc.) and write into arbitrary number of output “files”. See FFmpeg documentation for further details about how FFmpeg command line options and arguments work.

## FFMPEG installation

First set up a new virtual environment in Anaconda. The Anaconda environment is set up in Python 3.6.6 version. Enter te Python virtual environment use command

 > **activate** _environment_name_

To install ffmpy3 inside the environment. Use the command

 > **pip install ffmpy3**

