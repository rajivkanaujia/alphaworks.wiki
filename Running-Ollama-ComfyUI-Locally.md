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

# Installing ComfyUI Manager

This guide assumes ComfyUI is cloned at `~/Development/git/ComfyUI`. The usual Manager installation places its repository inside `custom_nodes`, which makes the ComfyUI checkout dirty.

Instead, clone ComfyUI-Manager beside ComfyUI and link it into `custom_nodes`:

```
~/Development/git/
├── ComfyUI/           # upstream ComfyUI clone; keep clean
├── ComfyUI-Manager/   # external Manager clone
```


## Clone ComfyUI-Manager

```
$ cd ~/Development/git

$ pwd
/Users/rajiv/Development/git

$ git clone https://github.com/comfy-org/ComfyUI-Manager
Cloning into 'ComfyUI-Manager'...
remote: Enumerating objects: 32252, done.
remote: Counting objects: 100% (752/752), done.
remote: Compressing objects: 100% (353/353), done.
remote: Total 32252 (delta 590), reused 399 (delta 399), pack-reused 31500 (from 4)
Receiving objects: 100% (32252/32252), 179.43 MiB | 37.92 MiB/s, done.
Resolving deltas: 100% (23917/23917), done.
```

## Create a symlink 

Define the External ComfyUI Manager source and the expected symlink path.

```
$ ln -s /Users/rajiv/Development/git/ComfyUI-Manager \
  /Users/rajiv/Development/git/ComfyUI/custom_nodes/ComfyUI-Manager
```

To make it clean, we will create a ComfyUI launcher script later. A sample launcher script is provided at the end of wiki.

**Restart ComfyUI**. Look for ComfyUI-Manager text in the ComfyUI console. If you see the ComfyUI-Manager text, then the symlink was created successfully.

```

[INFO] setup plugin alembic.autogenerate.schemas
[INFO] setup plugin alembic.autogenerate.tables
[INFO] setup plugin alembic.autogenerate.types
.
.
.
[INFO] Starting server

[INFO] To see the GUI go to: http://127.0.0.1:8188
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/alter-list.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/model-list.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/github-stats.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/custom-node-list.json
[INFO] [ComfyUI-Manager] default cache updated: https://raw.githubusercontent.com/ltdrdata/ComfyUI-Manager/main/extension-node-map.json
```
<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_003.png" width=70% height=70%>



# Configure local Ollama for ComfyUI

To use Ollama with ComfyUI, you need to configure the Ollama server to be accessible from the ComfyUI server. Here are the steps to configure local Ollama for ComfyUI:

## Verify Ollama
```
$ ollama list
NAME                  ID              SIZE      MODIFIED
qwen2.5-coder:1.5b    d7372fd82851    986 MB    32 hours ago
deepseek-r1:14b       c333b7232bdb    9.0 GB    32 hours ago
mistral:latest        6577803aa9a0    4.4 GB    32 hours ago
qwen3-coder:30b       06c1097efce0    18 GB     32 hours ago
llama3.2:latest       a80c4f17acd5    2.0 GB    32 hours ago
```

Verify that Ollama is running:
```
$ curl http://127.0.0.1:11434/api/tags
```

## Configure ComfyUI to use Ollama
- Start ComfyUI using your startup script so the Manager link is created.
- In ComfyUI, open **Manager --> Install Custom Nodes**.
- Search for **comfyui-ollama**.
- Select the one by **Stav Sapir** and install it.
- Restart ComfyUI.

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_004.png" width=70% height=70%>
<br>
<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_005.png" width=70% height=70%>


# Building your first ComfyUI Workflow

This workflow uses Ollama to write the positive prompt, then uses a normal ComfyUI checkpoint to generate and save an image. Ollama alone does not generate the image.

**Create a workflow containing**:
- Ollama Connectivity
- Ollama Generate
- optionally, Ollama Options

Note: There is no “Create workflow” button. A workflow is simply the nodes placed on the canvas.

**First, confirm the Ollama extension is actually loaded**:
  1. Restart ComfyUI after installing comfyui-ollama.
	2. In the browser, hard refresh with ⌘⇧R.
	3. On an empty part of the canvas, double-click.
	4. Type Ollama.

You should see nodes named:
- Ollama Connectivity
- Ollama Generate
- Ollama Options
- Ollama Chat

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_006.png" width=70% height=70%>

## First Minimal Workflow
Once the mentioned nodes appear, create this minimal workflow:
```
Ollama Connectivity --> Ollama Generate --> CLIP Text Encode (positive) --> your image workflow
```
Ollama Connectivity connects to Ollama, which generates text based on the input. The generated text is then encoded using CLIP Text Encode (positive) to prepare it for the image workflow.

## Ollama Connectivity
In Ollama Connectivity, set:
- Host: http://127.0.0.1:11434
- Model: llama3.2:latest

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_007.png" width=50% height=50%>

## Ollama Generate
Add Ollama Generate node. Give the Generate node a system instruction and request, for example:

**System prompt**: 
- Write a concise, detailed, photographic image-generation prompt.
Return only the prompt; do not explain it.

**User prompt**: 
- A cinematic nighttime street scene in Tokyo during rain, neon reflections, 35mm film.

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_008.png" width=50% height=50%>

## CLIP Text Encode (positive)
Add CLIP Text Encode (Prompt) node and rename it to CLIP Text Encode (positive)
<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_009.png" width=50% height=50%>

## Connect the nodes 
See the diagram. Connect the Generate node’s text result to your image workflow’s positive CLIP Text Encode input.
Start with llama3.2:latest or qwen2.5-coder:1.5b; they will be much less demanding alongside ComfyUI than deepseek-r1:14b or qwen3-coder:30b.

<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_010.png" width=70% height=70%>

# Adding Image Generation nodes to the workflow

## Target workflow 
```
Ollama Connectivity → Ollama Generate → CLIP Text Encode (positive)
                        ↓
  Checkpoint Loader → KSampler → VAE Decode → Save Image
```
A standard ComfyUI image workflow also needs:
- Checkpoint Loader
- Empty Latent Image
- CLIP Text Encode (negative)
- KSampler
- VAE Decode
- Save Image

## Connections
- Checkpoint Loader MODEL → KSampler model
- Checkpoint Loader CLIP → positive CLIP Text Encode clip
- Checkpoint Loader CLIP → negative CLIP Text Encode clip
- Ollama Generate result → positive CLIP Text Encode text
- positive CLIP Text Encode CONDITIONING → KSampler positive
- negative CLIP Text Encode CONDITIONING → KSampler negative
- Empty Latent Image LATENT → KSampler latent_image
- KSampler LATENT → VAE Decode samples
- Checkpoint Loader VAE → VAE Decode vae
- VAE Decode IMAGE → Save Image images

The steps will be detailed in next section. 
The Save Image node is the output node that removes the error. Use a known working image workflow/template first, then replace only its positive prompt text with the Ollama-generated result.

## Steps to build the workflow

1. Keep your existing nodes:
    * Ollama Connectivity
    * Ollama Generate
    * CLIP Text Encode (Positive)

2. Connect the Ollama Connectivity node to Ollama Generate. 
    * Connect `Ollama Connectivity connection → Ollama Generate connectivity`
    * On Ollama Generate, use:
      * System:
        ```
        Write a concise, detailed, photographic image-generation prompt. 
        Return only the prompt; do not explain it.
        ```
      * Prompt:
        ```
        A cinematic nighttime street scene in Tokyo during rain, neon reflections, 35mm film.
        ```
3. On the positive CLIP Text Encode (Positive) node, right-click it and choose Convert text to input. 
    * Connect: `Ollama Generate result → positive CLIP Text Encode text`
4. Add these nodes by double-clicking a blank part of the canvas and searching each name:
    * Load Checkpoint
        * In Load Checkpoint, select an available checkpoint from the ckpt_name dropdown. 
    * CLIP Text Encode (Prompt) ← add a second one for negative prompt
        * Rename it to `CLIP Text Encode (Negative)`
        * In this second CLIP Text Encode (Negative) node, manually enter this negative prompt: 
            * `blurry, low quality, distorted, text, watermark`
        * Do not convert this negative text field to an input.
    * Empty Latent Image
        * width: 512
        * height: 512
        * batch_size: 1
    * KSampler
        * seed: 12345
        * steps: 20
        * cfg: 6
        * sampler_name: euler
        * scheduler: normal
        * denoise: 1.0
    * VAE Decode
    * Save Image

## Wire these nodes to generate image
The Ollama node generates the image prompt, ComfyUI generates the image, and Save Image writes it to ComfyUI’s output folder.
Wire the normal image-generation nodes exactly like this:
* Load Checkpoint MODEL → KSampler model
* Load Checkpoint CLIP → positive CLIP Text Encode clip
* Load Checkpoint CLIP → negative CLIP Text Encode clip
* positive CLIP Text Encode CONDITIONING → KSampler positive
* negative CLIP Text Encode CONDITIONING → KSampler negative
* Empty Latent Image LATENT → KSampler latent_image
* KSampler LATENT → VAE Decode samples
* Load Checkpoint VAE → VAE Decode vae
* VAE Decode IMAGE → Save Image images

The finished structure is:
```
Ollama Connectivity → Ollama Generate → Positive CLIP Text Encode
                       ↓
Load Checkpoint → KSampler → VAE Decode → Save Image
      ├─ CLIP → Positive CLIP Text Encode → KSampler
      ├─ CLIP → Negative CLIP Text Encode → KSampler
      └─ VAE  → VAE Decode
Empty Latent Image → KSampler
```

At the end, the workflow will look similar to the image below. 
<br>
<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_011.png" width=70% height=70%>
<br>


Click Run to Queue the Prompt. Check the generated image.

  * Image is generated at ComfyUI/output folder
`/Users/rajiv/Development/git/ComfyUI/output`. We will change this location too later in the next section.

  * Workflows are saved at 
`/Users/rajiv/Development/git/ComfyUI/user/default/workflows/`. We will change this location too later in the next section.
    <img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/comfyui_012.png" width=40% height=40%>


# Organizing your ComfyUI structure

This layout keeps the upstream ComfyUI clone clean while placing workflows and generated images in separate, manageable locations.

Use the following structure:

```
~/Development/git/
├── ComfyUI/              # upstream ComfyUI clone; keep clean
├── ComfyUI-Manager/      # external Manager clone
└── ComfyUI-Workflows/    # your private GitHub repository
```

In ComfyUI-Workflows, store only small, versionable files:

```
ComfyUI-Workflows/
├── workflows/          # saved ComfyUI .json workflow files
├── notes/              # model/prompt/setup notes
├── README.md
└── .gitignore
```

Make ComfyUI's saved-workflows directory a symlink to the separate workflow repository:
```
ComfyUI/user/default/workflows
    → ~/Development/git/ComfyUI-Workflows/workflows
```

If the existing `workflows` directory is empty, remove it first, then create the link:

```bash
$ rmdir /Users/rajiv/Development/git/ComfyUI/user/default/workflows
$ ln -s /Users/rajiv/Development/git/ComfyUI-Workflows/workflows \
  /Users/rajiv/Development/git/ComfyUI/user/default/workflows
```

Then when you use Save in ComfyUI, the JSON workflow is saved directly into ComfyUI-Workflows/workflows, not inside the ComfyUI clone.

The launcher starts ComfyUI with a dedicated output directory:
```
python main.py --output-directory "$HOME/Downloads/ComfyUI-Renders"
```

This keeps generated images separate in `ComfyUI-Renders`:
```
--output-directory /Users/rajiv/Downloads/ComfyUI-Renders
```

# 5. ComfyUI scripts

The maintained [ComfyUI scripts](Scripts#comfyui) include the iTerm2 panel layout and the reason for the script design.

## 5.1 Start ComfyUI ##

Use [`comfyui_start.sh`](Scripts#comfyui) to create or verify the ComfyUI-Manager link, prepare the render directory, and start ComfyUI.

## 5.2 Stop ComfyUI ##

Use [`comfyui_stop.sh`](Scripts#comfyui) to stop ComfyUI and optionally remove the ComfyUI-Manager symlink.

## 5.3 Update ComfyUI ##

Use [`comfyui_update.sh`](Scripts#comfyui) to update ComfyUI and ComfyUI-Manager and refresh their Python requirements.

---

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
