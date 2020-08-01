## Python setup
Hardware is controlled via Python 3 interface provided here--tested specifically with Python 3.7. Python 3 can be obtained via the [Anaconda distribution](https://www.anaconda.com/products/individual), which includes many of the dependencies required here and many packages useful for scientific programming. Pyserial may or may not come pre-installed with your Anaconda distribution. If not install pyserial before using this package.

Packages needed for this project include:
- Numpy
- Matplotlib
- Pyserial
- H5py
- Pillow

## Running an experiment
Execute `wheel.py` to begin experimentation. This can be done a number of ways, including executing `python path/to/wheel.py` from the terminal/command prompt. If you are using Windows, your Anaconda installation will likely require you to open the "Anaconda Prompt" instead of the normal command prompt in order to activate the conda environment.

A user interface will appear where experimental conditions and metadata can be entered. The interface will also upload parameters to the Arduino and begin experimentation.

### Workflow
1. Define parameters
2. Upload parameters to Arduino
3. Define file to save data to
4. Start experiment

### Uploading to Arduino
Choose the port corresponding to the Arduino you will use for hardware control. If you are unsure which port, unplug the Arduino and look for the port that disappeared. Ports can be refreshed using the <kbd>↻</kbd> button. When the correct port is identified and selected, upload parameters to the Arduino by pressing the <kbd>Upload</kbd> button.

### Notes
Notes can be edited until the session ends. All other data is locked when you begin the session.

### Saved file
Data is stored as an HDF5 file. You can append data from multiple sessions into a single HDF5 file by selecting save file destination. Data is organized by date and subject.