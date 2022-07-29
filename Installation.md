# Overall
**PanGraphViewer** is written in ``python3`` and can run on ``Windows``, ``macOS`` and ``Linux`` systems. 

There are two ``PanGraphViewer`` versions: **Desktop-based version** and **Web browser-based version**

To make it easy to run ``PanGraphViewer``, we strongly encourage users to use ``miniconda3`` to install all dependencies.

## Miniconda3 
Depending on the system, users can download the latest ``miniconda3`` at

* [The Windows version](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe)
* [The macOS version](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh)
* [The Linux version](https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh)

## Dependency installation
After the installation of ``miniconda3``, users may follow the steps below to install ``PanGraphViewer``

### Desktop-based PanGraphViewer
#### On Windows
1. User need to find or search **Anaconda Powershell Prompt (miniconda3)** and then open it.
2. Users are encouraged to set a ``PanGraphViewer`` environment by using
    ```
    conda create -n PanGraphViewer
    ```
    After typing ``y``, users can activate the ``PanGraphViewer`` env by using 
    ```
    conda activate PanGraphViewer
    ```
3. Users can follow the command line below to install the python3 libraries
 
    **Using conda**
    ```
    conda config --add channels conda-forge
    conda config --add channels bioconda
    conda install pyqt pyqtwebengine configparser pandas bokeh==2.2.3 dna_features_viewer natsort attrdict networkx jinja2==3.0
    ```
    **Using pip** [This is not recommended]
    
    Users need to find the downloaded ``panGraphViewer`` package, for example in the ``Downloads`` folder

    ```
    conda install pip
    pip install -r C:\Users\%USERNAME%\Downloads\panGraphViewer\panGraphViewerApp\requirements_windows.txt
    ```
4. Install cmd tools
    ```
    conda install m2-base pyfaidx
    ```

