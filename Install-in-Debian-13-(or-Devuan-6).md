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

## pip dependency error: types-seaborn

In case of error:

```console
% pip install -r requirements.txt
…
Installing collected packages: altgraph, pyqtgraph, pyinstaller-hooks-contrib, kiwisolver, ftfy, fonttools, cycler, pyinstaller, matplotlib
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed. This behaviour is the source of the following dependency conflicts.
types-seaborn 0.13.2 requires pandas-stubs, which is not installed.
types-seaborn 0.13.2 requires matplotlib>=3.8; python_version >= "3.9", but you have matplotlib 3.5.3 which is incompatible.
Successfully installed altgraph-0.17.5 cycler-0.12.1 fonttools-4.62.1 ftfy-6.3.1 kiwisolver-1.5.0 matplotlib-3.5.3 pyinstaller-6.20.0 pyinstaller-hooks-contrib-2026.4 pyqtgraph-0.12.4
```

This particular case happened because of installed package `python3-typeshed`, which also provides a "purely virtual" package `python3-types-seaborn` (and which is required by `python3-pylsp`).

Workaround:

```sh
mv /usr/lib/python3/dist-packages/types_seaborn-0.13.2.dist-info /usr/lib/python3/dist-packages/types_seaborn-0.13.2.dist-info.DEL_for_SonicEval
```