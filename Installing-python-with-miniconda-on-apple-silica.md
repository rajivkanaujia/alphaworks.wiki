> **Mac platform:** go [here](https://github.com/rajivkanaujia/alphaworks/wiki/Installing-python3-on-Mac) for Intel-based Macs instruction.

# Uninstall python and restore default OS Python installation #
Once you have various version of python installed and everything is now complicated, its time to clean up and restore default OS Python installation. Since all my python versions are installed via Homebrew, I can simply remove them and restore default OS Python installation.
```
$ brew uninstall --ignore-dependencies --force python@* python
$ brew autoremove
$ rm -rf ~/Library/Caches/pip
$ rm -rf ~/.cache/pi
```

Check for Mac version has been restored
```
$ which python3
/usr/bin/python3 <--- this is apple shipped one.

$ python3 --version
Python 3.9.6
```

# Install miniconda
miniconda will be used to manage python packages. This allows the users to use many versions of python in a single environment. 
```
$ brew install --cask miniconda
✔︎ JSON API packages.arm64_tahoe.jws.json             Downloaded   15.3MB/ 15.3MB
==> Would install 1 cask:
miniconda
==> Fetching downloads for: miniconda
✔︎ Cask miniconda (py314_26.5.3-2)                    Downloaded  155..
.
.
.
Installing base environment...

Preparing transaction: ...working... done
Executing transaction: ...working...
done
installation finished.
==> Linking Binary 'conda' to '/opt/homebrew/bin/conda'
🍺  miniconda was successfully installed!
```

Restart your terminal / iTerm. Accept miniconda license agreement.
```
$ conda
usage: conda [-h] [-v] [--no-plugins] [-V] COMMAND ...

-------
$ conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
accepted Terms of Service for https://repo.anaconda.com/pkgs/r
```

## Create python environments using miniconda

```
$ conda create -n py_env_311 python=3.11 -y
2 channel Terms of Service accepted
Retrieving notices: done
Channels:
 - defaults
Platform: osx-arm64
Collecting package metadata (repodata.json): done
Solving environment: done

## Package Plan ##
.
.
.
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate py_env_311
#
# To deactivate an active environment, use
#
#     $ conda deactivate

Channel "defaults" has the following notices:
  [info] -- Tue Jun  9 00:00:00 2026
  PyTorch 2.12 with CUDA support is now available to install with your current channel (Anaconda Main). Learn more: https://anaconda.org/main/pytorch?utm_source=channel_notices

WARNING conda.conda_pypi.main:notify_externally_managed_future(156):
  Did you know? You can install many PyPI packages with conda
  using the conda-pypi beta. Get started:
    https://docs.conda.io/projects/conda/en/stable/new-features.html
```

To have various version of python, following were installed
```
$ conda create -n py_env_310 python=3.10 -y
$ conda create -n py_env_311 python=3.11 -y
$ conda create -n py_env_312 python=3.12 -y
$ conda create -n py_env_314 python=3.14 -y
```

## Initialize conda environment
Initialize conda environment and restart the shell/terminal/iTerm
```
$ conda init bash
no change     /opt/homebrew/Caskroom/miniconda/base/condabin/conda
no change     /opt/homebrew/Caskroom/miniconda/base/bin/conda
no change     /opt/homebrew/Caskroom/miniconda/base/bin/activate
no change     /opt/homebrew/Caskroom/miniconda/base/bin/deactivate
no change     /opt/homebrew/Caskroom/miniconda/base/etc/profile.d/conda.sh
no change     /opt/homebrew/Caskroom/miniconda/base/etc/fish/conf.d/conda.fish
no change     /opt/homebrew/Caskroom/miniconda/base/shell/condabin/Conda.psm1
no change     /opt/homebrew/Caskroom/miniconda/base/shell/condabin/conda-hook.ps1
no change     /opt/homebrew/Caskroom/miniconda/base/lib/python3.14/site-packages/xontrib/conda.xsh
no change     /opt/homebrew/Caskroom/miniconda/base/etc/profile.d/conda.csh
modified      /Users/rajiv/.bash_profile

==> For changes to take effect, close and re-open your current shell. <==
```

**Note: After running this, your terminal will start up normally without (base). You will just need to manually type** 'conda activate your_environment_name' **whenever you want to work on your projects.**


Check right python env etc and activate via `conda`. Note the prefix on the shell indicating the environment. Blow example shows the environment name `py_env_314` and the path to the python executable.

```
$ python3 -c "import sys; print(sys.executable)"
/Library/Developer/CommandLineTools/usr/bin/python3

$ conda activate py_env_314
(py_env_314) $ python3 -c "import sys; print(sys.executable)"
/opt/homebrew/Caskroom/miniconda/base/envs/py_env_314/bin/python3
```

To switch and activate another environment, you can use the `conda activate` command followed by the environment name.


## VS Code Extension for Conda Management 
If you want to stay strictly inside VS Code without switching applications, you can install a community extension that embeds a graphical checklist.

1. Open the VS Code Extensions Marketplace (⌘ + Shift + X).
2. Search for Conda Wingman and click Install.
    * Once installed, you will see a  new Conda leaf icon will appear in your left-hand activity bar.
3. Click the icon, expand your custom environment, and it will list out your packages visually.


## Other extensions to install on VS Code
* Python, Jupyter and Pylance extensions from Microsoft
* Conda Wingman from David Saunders
* Atom One Dark Theme from Mahmoud Ali

### Configure interactive shortkey for Jupyter
To start the interactive window of Jupyter, you can enable shift+enter key in VS Code.

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/python_jupyter_vscode.png" width=70% height=70%>

<br>

---
**Note**: If you like the instructions here, please refer it on your posts/documentation. Contact me if there are corrections needed.