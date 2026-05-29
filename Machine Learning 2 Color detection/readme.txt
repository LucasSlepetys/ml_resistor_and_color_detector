# Agnostic AI Resistor Scanner

Welcome to the live Computer Vision pipeline! This software uses standard geometry, 1D signal processing, and a Random Forest Machine Learning model to visually identify resistor bands and calculate their Ohms while rejecting ambient glare.

## How to Install and Run

### Option A: Using Conda (Recommended)
1. Open your Anaconda Prompt or terminal.
2. Navigate to this folder.
3. Run this command to build the environment:
   `conda env create -f environment.yml`
4. Activate the environment:
   `conda activate resistor_ai_env`
5. Boot up Jupyter Lab:
   `jupyter lab`

### Option B: Using Standard Python (PIP)
1. Open your terminal or command prompt.
2. Navigate to this folder.
3. Install the dependencies:
   `pip install -r requirements.txt`
4. Boot up Jupyter Lab:
   `jupyter lab`

## How to use the Software
1. Open `MAIN_FILE_Visualization_Live_Resistor_Detector.ipynb`.
2. Run the cell. 
3. Hold a resistor horizontally in front of your webcam.
4. Press **'L'** to switch from the standard HUD to the 21-Screen Interactive X-Ray Dashboard!
5. Use **'N'** (Next) and **'B'** (Back) to step through the mathematical pipeline.
6. Press **'Q'** to safely close the camera and quit.