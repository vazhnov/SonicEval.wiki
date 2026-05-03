Install mandatory packages:

```sh
sudo apt-get -V --no-install-recommends install python3-venv python3-pip python3-setuptools python3-dev build-essential
sudo apt-get -V install portaudio19-dev python3-pyaudio
```

Install some Python packages to reduce amount of packages in the virtual environment (`venv`):

```sh
sudo apt-get -V install python3-psutil python3-numpy
sudo apt-get -V --no-install-recommends install python3-pyqt5 python3-scipy
```

Create a virtual environment (`venv`) as a "normal" user account, **not** as `root` user:

```sh
python3 -m venv --system-site-packages /tmp/my_venv
source /tmp/my_venv/bin/activate
```

Copy the code:

```sh
git clone https://github.com/F33RNI/SonicEval
cd ./SonicEval
```

Install:

```console
$ pip install -r requirements.txt
…
Successfully installed altgraph-0.17.5 cycler-0.12.1 fonttools-4.62.1 ftfy-6.3.1 kiwisolver-1.5.0 matplotlib-3.5.3 pillow-12.2.0 pyinstaller-6.20.0 pyinstaller-hooks-contrib-2026.4 pyparsing-3.3.2 pyqtgraph-0.12.4 python-dateutil-2.9.0.post0 six-1.17.0 wcwidth-0.7.0
```