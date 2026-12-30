**Project**

Repository: https://github.com/DepthAnything/Depth-Anything-V2.git

Exact commit: a561b849ebae10a6f5ef49e26c83cbbcd36c71bf

Inference task: Monocular Depth Estimation

**Repo map**

Environment: requirements.txt

Entry point: run.py

Model: Depth-Anything-V2-Small (checkpoint downloaded manually, see Environment setup)

Input: assets/examples/demo01.jpg

Output: vis_depth/demo01.png

**Environment setup**
```text
git clone https://github.com/DepthAnything/Depth-Anything-V2.git
cd Depth-Anything-V2
uv python install 3.10
uv venv --python 3.10
source .venv/bin/activate
uv pip install -r requirements.txt
mkdir -p checkpoints
curl -L -o checkpoints/depth_anything_v2_vits.pth https://huggingface.co/depth-anything/Depth-Anything-V2-Small/resolve/main/depth_anything_v2_vits.pth
```

**Inference** 
```text
python run.py --encoder vits --img-path assets/examples/demo01.jpg --outdir vis_depth
```

**One real failure**

Category: Git Authentication & Divergent Branches

Root cause: GitHub no longer supports account password authentication for terminal Git operations, and the local repository history diverged from the remote initialization.

Minimal fix: Generated a Personal Access Token (PAT) and performed a force push to sync the repository.

**AI agent check**

Which AI coding agent did you use?: Gemini, Claude

What did it change?: Guided through resolving git divergent branch merges, updating remote URLs with PAT, and setting up the README structure. Claude pointed out the wrong cd folder name, the missing exact commit and the missing model download step in this README, and suggested the corrections.

How did you verify the change?: Verified that the depth map was successfully generated under vis_depth/demo01.png and successfully pushed to the GitHub repository. A classmate then followed the corrected README from a fresh clone and got the same depth map.
