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
1. Open ``powershell`` or ``terminal``
    
    ***On Windows***

    Users need to find or search ``Anaconda Powershell Prompt (miniconda3)`` and then open it.

    ***On Linux/macOS*** 
   
    Users need to find or search ``Terminal`` and then open it.

2. **[Optional]** Users can set a ``PanGraphViewer`` environment by using 
    ```
    conda create -n PanGraphViewer
    ```
    After typing ``y``, users can activate the ``PanGraphViewer`` env by using 
    ```
    conda activate PanGraphViewer
    ```
3. Users can follow the command line below to install the python3 libraries
 
    ```
    conda config --add channels conda-forge
    conda config --add channels bioconda
    conda install pyqt pyqtwebengine configparser pandas bokeh==2.2.3 dna_features_viewer natsort attrdict networkx jinja2==3.0
    ```
4. Other python3 libraries
 
    ***On Windows***
    ```
    conda install m2-base pyfaidx
    ```

    ***On Linux/macOS***
    ```
    conda install pysam 
    ```

### Web browser-based PanGraphViewer



