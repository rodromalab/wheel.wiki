Hardware is controlled via Python 3 interface provided here--tested specifically with Python 3.7. Python 3 can be obtained via the [Anaconda distribution](https://www.anaconda.com/products/individual), which includes many of the dependencies required here and many packages useful for scientific programming. Additionally, pyserial will need to be installed as it's not included in the Anaconda distribution by default.

## Running an experiment
Execute `wheel.py` to begin experimentation. This can be done a number of ways, including executing `python path/to/wheel.py` from the terminal/command prompt. A user interface will appear where experimental conditions and metadata can be entered. The interface will also upload parameters to the Arduino and begin experimentation.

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
Data is stored as an HDF5 file. If an HDF5 file that already exists is selected as the save file, new data will be appended to it. Data is organized by date and subject.