# Introduction to MATLAB and Toolbox Installation

## What is MATLAB?

MATLAB (short for Matrix Laboratory) is a high-level programming environment and language widely used for numerical computing, data analysis, algorithm development, and visualization. It provides a user-friendly interface for engineers and scientists to perform complex computations easily.

## Installing MATLAB

To begin using MATLAB:

1. Visit the [MathWorks official website](https://www.mathworks.com/products/matlab.html) and select the appropriate license for your needs (student, academic, commercial, or trial).
2. Download the installation package compatible with your operating system (Windows, macOS, or Linux).
3. Run the installer and follow the on-screen instructions.
4. After installation, launch MATLAB and activate your license using your MathWorks account credentials.

## Installing a Toolbox in MATLAB

Toolboxes are add-ons that provide specialized functionality beyond the core MATLAB environment, such as signal processing, image analysis, or statistics.

### Manual Toolbox Installation

The Finnee 2025 toolbox can be obtained in the [GitHub finnee2024 repository](https://github.com/glerny/Finnee2024)

1. Extract the toolbox folder to a known location on your computer.
2. In MATLAB, open the Command Window.
3. Add the toolbox folder and subfolders to MATLAB’s path with the command:  
addpath(genpath('full_path_to_toolbox_folder'))

4. Save the path for future sessions with:  
savepath

## Running Toolbox Functions

After installation, you can use the toolbox functions in your MATLAB scripts or from the command window.
