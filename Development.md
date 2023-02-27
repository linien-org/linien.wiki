## Setting up the development environment

It is recommended to setup a dedicated devolpment python environment to avoid any conflicts with other packages on your computer. To do so either use [virtualenv](https://pypi.org/project/virtualenv/) or a conda environment with Python >=3.8. With conda, this is achieved by running

```bash
conda create -n linien_dev python=3.10
conda activate linien_dev
```

We recommend to install packages for [linting](https://flake8.pycqa.org),[code formatting](https://black.readthedocs.io/en/stable/), [sorting imports](https://github.com/PyCQA/isort), [testing](https://docs.pytest.org) and [checking formatting automatically](https://pre-commit.com/) by running

```bash
pip install black isort pytest pre-commit
```

Note that the code in `gateware`, i.e. the `migen` code should not be formatted with black: the syntax of migen is too different from standard python that applying black leads to horrible formatting. This is recorded in the `pyproject.toml` but it might not be honored by your IDE.

```
pre-commit install
```

from the repository's parent directory. If you don't adhere to these standards there is a bot roaming around on this repository that will complain!


## Getting Linien

Linien consists of four packages, `linien-common` (shared between server and client), `linien-client` (client components for communication with the RedPitaya), `linien-gui` (graphical interface on the client side) and `linien-server` (the components that run on the RedPitaya) that all reside inside the Linien repository. Below, we describe how to install the individual packages on your computer and RedPitaya, respectively.

### Branching

We use [git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) as a branching model.

If you use the `git flow` addon: we use the standard settings except for a `v` as the tag prefix.

### Install Git LFS
We use [Git LFS](https://git-lfs.com/) for storing the bitstream for the FPGA. Please make sure that it is installed prior to cloning the repository. Due to the very old Ubuntu version running the RedPitaya, Git LFS is not available there and it is thus necessary to manually copy `linien.bin` to the RedPitaya, see below.

### On the development computer

On your computer, run

```bash
git clone https://github.com/linien-org/linien.git
cd linien
git checkout develop
pre-commit install # for automatically checking commits with isort and black
```

to clone the repostiory, checkout the development branch and configuring `pre-commit`. If you want to add a specific feature, please create a feature branch off of the `develop` branch (see [git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow))

By default, Linien makes sure that the server- and client-side match. This check is skipped if you use a development version: to achieve this, chage the version in all four `setup.py` inside the `linien-*` directories to something that contains the string `dev`, e.g. `0.6.0.dev`.

Next, install the three client-side packages in editable mode using pip:

```bash
cd linien-common
pip install -e .
cd ../linien-client
pip install -e .
cd ../linien-gui
pip install -e .
```

This allows you to modify the source code and automatically apply the chages without having the reinstall the packages every time.

If everything worked, you should be able to run the GUI by simply running

```bash
linien
```

#### Optional: Install fake server

There is the possibility to start a fake server, for example to test the GUI without a RedPitaya. Simply install the `linien-server` package on the computer via

```bash
cd linien-server
pip install -e .
```
and run the fake server with

```bash
linien-server --fake
```


### On the RedPitaya

Login to your RedPitaya via SSH and clone the repository as above:

```bash
git clone https://github.com/linien-org/linien.git
cd linien
git checkout develop
```

Since currently Git LFS is not available on the RedPitaya, you have to manually copy the file `linien-server/linien_server/linien.bin` from the development computer to the RedPitaya in order for the server to run.

Again, change the version in the `setup.py` files inside `linien-common` and `linien-server` and install the packages in editable mode via

```bash
cd linien-common
pip3 install -e .
cd ../linien-server
pip3 install -e .
```

Note that `pip3` has to be used specifically.

In addition, you need to install some other requirements by running

```bash
bash linien-server/linien_server/linien_install_requirements.sh
```

Once this is done, you should be able to run the server via

```bash
linien-server
```

on the RePitaya.

## Testing
Our tests are based on `pytest`. To run all tests locally with your current environment, run
```
pytest . 
```
from the project root. Note that some tests are very slow! You can deselect the slow tests with  the option`-m "not slow"`

## Architecture

Linien contains three components:
* The client (`linien-client`): Connects to the server
* The server (`linien-server`): Handles connections from the client, runs long-running tasks like the autolock or the optimization algorithm. Connects to the acquisition process for communication with the FPGA.
* The acquisition process: Handles the low-level communication with the FPGA (reading / writing registers)


Furthermore, there is a graphical user interface (`linien-gui`) for the client and a shared library `linien-common`.

The communication between the components uses [rpyc](https://rpyc.readthedocs.io/en/latest/).

For development purposes, you can run the first two components on your local machine to simplify debugging. Only the acquisition process has to run on the RedPitaya. In a production version of linien, server and acquisition process run on the RedPitaya.

## Running the code

**Note: ** This section seems to be outdated. Until it is updated, have a look at [this issue](https://github.com/linien-org/linien/issues/300) for instructions.

Before running the development version check that no production version of the server is running on the RedPitaya by executing `linien_stop_server` on the RedPitaya. Now you need to have an FPGA bitstream at `linien/server/linien.bin`. You have two choices:
* [Build the gateware](#building-the-fpga-image): this makes sense if you want to change the FPGA programming.
* Use the gateware of the latest release: if you just want to work on the python client or server code without touching the FPGA gateware, this approach is right for you as it is way easier:
    * Install linien-server using pip: `pip3 install linien-server`
    * Find out where it was installed to: `python3 -c "import linien; print(linien.__path__)"`
    * In that folder go to linien/server and copy this file to your development server folder.

Now you can launch the client

```
python3 linien/gui/app.py
```

and you can connect to your RedPitaya.
If you have set `checked_out_repo/linien/VERSION` to dev ([see above](#development)), this automatically uploads your local code to the RedPitaya and starts the server.
The FPGA bitstream will also be transferred to the RedPitaya and loaded on the FPGA.

## Run server locally

** Note: **: This does currently (v0.6.0) not seem to work, see issue [#309](https://github.com/linien-org/linien/issues/309).

For debugging it may be helpful to execute the server component on your machine (e.g. if you want to work on the autolock and want to plot the spectra). In order to make this work, you have to start `/linien/server/acquisition_process.py` on your RedPitaya using SSH. This process provides remote access to the FPGA registers. Then, you can run the server locally and connect to the FPGA registers:

```
linien-server --remote-rp=root:password@rp-f0xxxx.local
```

Now, you can start the client.

**Important**: Be sure not to connect your client to the RedPitaya, but to "localhost" instead.

## Building the FPGA image

For building the FPGA image, you need to install Xilinx Vivado first. Then, call `scripts/build_fpga_image.sh`. In the end, the bitstream is located at `linien/server/linien.bin`. **Note**: So far, this was tested only with Linux. It should work on Windows 10, though, when calling the script inside Windows Powershell.

## Setting up a Linux build system

The Linux version currently cannot be built with a Github action but has to be built manually. 


Currently we use virtual machines / docker images based on ubuntu 20.04. In both cases it is important to install some dependencies:

```
sudo apt-get install qttools5-dev-tools binutils
```

One option for a VM is to use a webtop that can be accessed via the browser. Here is a possible `docker-compose.yaml`:

```
version: "2.1"

services:
  webtop:
    image: lscr.io/linuxserver/webtop:ubuntu-xfce
    container_name: webtop
    security_opt:
      - seccomp:unconfined #optional
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Berlin
      - SUBFOLDER=/ #optional
      - KEYBOARD=en-us-qwerty #optional
    volumes:
      - webtop-data:/config
    ports:
      - 3001:3000
    shm_size: "1gb" #optional
    restart: no

volumes:
  webtop-data:
```


## Releasing a new version

First, update the version number in the `checked_out_repo/linien/VERSION` file. Then you can build and upload the package to pypi using `scripts/upload_pypi.sh`. Finally, build the standalone client using `build_standalone_client.sh` (you have
to do this on the platform you want to build the standalone client for). When on Windows 10, both scripts have to be started in Windows Powershell.

### Checklist

* Document changes in `CHANGELOG.md`
* Update `linien/VERSION` file
  * For development versions use a name like `0.4.3.dev1`
* If required: `scripts/build_fpga_image.sh`
* Upload to test.pypi.org using `upload_pypi.sh`
  * Install server on RP manually: `pip3 install -i https://test.pypi.org/simple/ linien-server==NEWVERSION`
  * Install client manually: `pip3 install -i https://test.pypi.org/simple/ linien==NEWVERSION`
  * Test
* Upload to regular pypi.org using `upload_pypi.sh`
* Build standalone client
  * Linux: Use Ubuntu VM
  * Windows: Use Github actions
* Create a github release
* In the end: Update `latest_version` file in linien repository such that old clients are informed of the new version

### Deprecated: flathub release


* Flathub release:
  * Corresponding repo is https://github.com/flathub/io.github.hermitdemschoenenleben.linien.git
  * Edit `io.github.hermitdemschoenenleben.linien.metainfo.xml`: Create a new `<release>` entry
  * `python3-linien.json`:
    * Modify this line: `"echo '0.4.2' > linien/VERSION"`
    * Specify the corresponding commit
  * `git push`
  * Build should appear here: https://flathub.org/builds/
  * In the end should be available here: https://flathub.org/apps/details/io.github.hermitdemschoenenleben.linien