> **Mac platform:** This guide documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running ComfyUI Locally

## Prerequaisites
Make sure you have brew and python installed
```
$ brew doctor
Your system is ready to brew.

$ python3 --version
Python 3.14.7
```

Check for PyTorch. If it's not found as shown in the message below, then it needs to be installed in next step. 

```
$ pip3 show torch
WARNING: Package(s) not found: torch

$ conda list torch
CondaValueError: No packages match 'torch'.
```

I use `conda` to manage my python installations. 
See [Installing python with miniconda on apple silica](https://github.com/rajivkanaujia/alphaworks/wiki/Installing-python-with-miniconda-on-apple-silica).

TLDR for python, conda and using envs: 
- `$ brew install --cask miniconda`
- To use python 3.12 you need to create a conda environment with python 3.12. `$ conda create -n py_env_312 python=3.12 -y`
- `$ conda init bash`
- `$ conda activate py_env_312`
- Your new prompt will have a prefix `(py_env_312) $`

### Install PyTorch and other dependencies

```
(py_env_312) 13:08 $ conda install pytorch torchvision torchaudio -c pytorch -y
2 channel Terms of Service accepted
Channels:
 - pytorch
 - defaults
Platform: osx-arm64
.
.
.
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
WARNING conda.conda_pypi.main:notify_externally_managed_future(156):
  Did you know? You can install many PyPI packages with conda
  using the conda-pypi beta. Get started:
    https://docs.conda.io/projects/conda/en/stable/new-features.html
```

### Validate if your local machine can even run ComfyUI

Check to confirm PyTorch can see your M5's powerful graphics cores (called MPS):
```
(py_env_312) $ python -c "import torch; print('PyTorch Version:', torch.__version__); print('M5 GPU Acceleration Available?:', torch.backends.mps.is_available())"
PyTorch Version: 2.5.1
M5 GPU Acceleration Available?: True
```

# Installing ComfyUI

ComfyUI is a Python package that can be installed using pip. Clone the ComfyUI repository into a directory of your choice. For example, I cloned it into the `ComfyUI` directory in my home directory. You can do this by running the following command in your terminal. Replace `~/Development/git/ComfyUI` with the path where you

```
$ cd ~/Development/git/

$ pwd
/Users/rajiv/Development/git

$ git clone https://github.com/Comfy-Org/ComfyUI
Cloning into 'ComfyUI'...
remote: Enumerating objects: 49204, done.
remote: Counting objects: 100% (323/323), done.
remote: Compressing objects: 100% (115/115), done.
remote: Total 49204 (delta 287), reused 208 (delta 208), pack-reused 48881 (from 4)
Receiving objects: 100% (49204/49204), 89.03 MiB | 14.16 MiB/s, done.
Resolving deltas: 100% (33393/33393), done.
```


--
ComfyUI is a Python application that needs some dependencies to run properly. These dependencies are listed in the requirements.txt file. To install these dependencies, you can use the pip3 command
**Go to the cloned folder using the** `cd` **command**. Check if you are at the right location.
```
$ cd ~/Development/git/ComfyUI

$ pwd
/Users/rajiv/Development/git/ComfyUI

$ pip3 install -r requirements.txt
```

Now we have ComfyUI installed

----
Test if its working
$ pwd
/Users/rajiv/Development/git/ComfyUI

## First run and resolving issues

Generally, there will not be any error. If there is an error, du an internet search to find a resolution. Paste the entire error on the search box. 

### Resolving version compatibility crash
In my example, the error is a version compatibility crash between comfy_kitchen and PyTorch occurring during the startup of ComfyUI

```
$ pwd
/Users/rajiv/Development/git/ComfyUI

$ python3 main.py
```

<details>
<summary>Click here to expand</summary>

```
$ python3 main.py
[INFO] setup plugin alembic.autogenerate.schemas
[INFO] setup plugin alembic.autogenerate.tables
[INFO] setup plugin alembic.autogenerate.types
[INFO] setup plugin alembic.autogenerate.constraints
[INFO] setup plugin alembic.autogenerate.defaults
[INFO] setup plugin alembic.autogenerate.comments
[INFO] setup plugin alembic.autogenerate.checkconstraint_byname
[WARNING] Could not autodetect AIMDO implementation, assuming Nvidia
[INFO] comfy-aimdo unsupported operating system: Darwin
[INFO] NOTE: comfy-aimdo currently only supports Windows and Linux
Traceback (most recent call last):
  File "/Users/rajiv/Development/git/ComfyUI/main.py", line 249, in <module>
    import comfy.utils
  File "/Users/rajiv/Development/git/ComfyUI/comfy/utils.py", line 25, in <module>
    import comfy.memory_management
  File "/Users/rajiv/Development/git/ComfyUI/comfy/memory_management.py", line 8, in <module>
    from comfy.quant_ops import QuantizedTensor
  File "/Users/rajiv/Development/git/ComfyUI/comfy/quant_ops.py", line 23, in <module>
    import comfy_kitchen as ck
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/__init__.py", line 3, in <module>
    from .backends import cuda as _cuda_backend  # noqa: F401
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/cuda/__init__.py", line 161, in <module>
    from comfy_kitchen.backends.eager import rope as _eager_rope  # noqa: E402
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/__init__.py", line 71, in <module>
    from .na import na3d
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/na.py", line 163, in <module>
    @torch.library.custom_op("comfy_kitchen::na3d", mutates_args=())
     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/torch/_library/custom_ops.py", line 133, in inner
    schema_str = torch.library.infer_schema(fn, mutates_args=mutates_args)
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/torch/_library/infer_schema.py", line 106, in infer_schema
    error_fn(
  File "/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/torch/_library/infer_schema.py", line 58, in error_fn
    raise ValueError(
ValueError: infer_schema(func): Parameter kernel_size has unsupported type list[int]. The valid types are: dict_keys([<class 'torch.Tensor'>, typing.Optional[torch.Tensor], typing.Sequence[torch.Tensor], typing.List[torch.Tensor], typing.Sequence[typing.Optional[torch.Tensor]], typing.List[typing.Optional[torch.Tensor]], <class 'int'>, typing.Optional[int], typing.Sequence[int], typing.List[int], typing.Optional[typing.Sequence[int]], typing.Optional[typing.List[int]], <class 'float'>, typing.Optional[float], typing.Sequence[float], typing.List[float], typing.Optional[typing.Sequence[float]], typing.Optional[typing.List[float]], <class 'bool'>, typing.Optional[bool], typing.Sequence[bool], typing.List[bool], typing.Optional[typing.Sequence[bool]], typing.Optional[typing.List[bool]], <class 'str'>, typing.Optional[str], typing.Union[int, float, bool], typing.Union[int, float, bool, NoneType], typing.Sequence[typing.Union[int, float, bool]], typing.List[typing.Union[int, float, bool]], <class 'torch.dtype'>, typing.Optional[torch.dtype], <class 'torch.device'>, typing.Optional[torch.device]]). Got func with signature (q: torch.Tensor, k: torch.Tensor, v: torch.Tensor, kernel_size: list[int], is_causal: list[bool], scale: float | None) -> torch.Tensor)
```
</details>

###Fixing error is caused by a type annotation incompatibility

Edit file. I am using VS Code to edit this.
`/opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/na.py`

```
$ ls -l /opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/na.py
-rw-r--r--@ 1 rajiv  admin  7424 Sep  3 14:19 /opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/na.py

$ code /opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages/comfy_kitchen/backends/eager/na.py
```
Add this import at the top:
`from typing import List`

Change the function signature:
**from**
```
def na3d(
    q: torch.Tensor,
    k: torch.Tensor,
    v: torch.Tensor,
    kernel_size: list[int],
    is_causal: list[bool] | None = None,
    scale: float | None = None,
) -> torch.Tensor:
```
**to**
```
def na3d(
    q: torch.Tensor,
    k: torch.Tensor,
    v: torch.Tensor,
    kernel_size: List[int],
    is_causal: List[bool],
    scale: float | None
) -> torch.Tensor:
```

### Upgrading PyTorch to process the change
```
$ pip install --upgrade torch torchvision torchaudio
Requirement already satisfied: torch in /opt/homebrew/Caskroom/miniconda/base/envs/py_env_312/lib/python3.12/site-packages (2.5.1)
Collecting torch
  Downloading torch-2.14.0-cp312-cp312-macosx_14_0_arm64.whl.metadata (38 kB)
.
.
.
    Found existing installation: torchvision 0.20.1
    Uninstalling torchvision-0.20.1:
      Successfully uninstalled torchvision-0.20.1
Successfully installed sympy-1.14.0 torch-2.14.0 torchaudio-2.11.0 torchvision-0.29.0
```

Restart your terminal. load the right python enviroment `$ conda activate py_env_312` and run the `python main.py` script again.

```
(py_env_312) 14:40 $ python main.py
[INFO] setup plugin alembic.autogenerate.schemas
[INFO] setup plugin alembic.autogenerate.tables
.
.
.
[INFO] Found comfy_kitchen backend eager: {'available': True, 'disabled': False, 'unavailable_reason': None, 'capabilities': ['adaln', 'apply_rope', 'apply_rope1', 'apply_rope1_', 'apply_rope_', 'apply_rope_split_half', 'apply_rope_split_half1', 'apply_rope_split_half1_', 'apply_rope_split_half_', .
.
.
.
0006_add_loader_path, Add loader_path column to asset_references.
[INFO] Database upgraded from None to 0006_add_loader_path
[INFO] Using RAM pressure cache.
[INFO] Starting server

[INFO] To see the GUI go to: http://127.0.0.1:8188
```

Your last message indicates success and that the server is running. You can access the GUI by visiting `http://127.0.0.1:8188`. 

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_001.png" width=70% height=70%>


## Add a model that works with ComfyUI

Using Stable Diffusion model. It is located at 
https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5/tree/main


Download the model 'v1-5-pruned-emaonly.safetensors' and place it in the ComfyUI checkpoint folder. Use curl to download the file directly to the needed folder.

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_002.png" width=70% height=70%>

<br>

```
$ cd ~/Development/git/ComfyUI/models/checkpoints

$ pwd
/Users/rajiv/Development/git/ComfyUI/models/checkpoints

$ curl -L -o "/Users/rajiv/Development/git/ComfyUI/models/checkpoints/v1-5-pruned-emaonly.safetensors" "https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors"

 $ ls -l /Users/rajiv/Development/git/ComfyUI/models/checkpoints/
total 8357224
-rw-r--r--@ 1 rajiv  staff           0 Sep  3 13:54 put_checkpoints_here
-rw-r--r--@ 1 rajiv  staff  4265146304 Sep  3 16:05 v1-5-pruned-emaonly.safetensors
```

---

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
