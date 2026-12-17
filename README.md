# AI Film Studio

A modular film-production skill framework for AI agents and local language models.

面向小说、剧本和虚拟电影制作的专业 Skill 体系。支持导演、编剧、美术、表演与动作、摄影、剪辑、声音及审片的分工协作。

> **Release status / 发布状态:** This repository is being initialized. Historical source archives are not yet uploaded. The instructions below describe the original packages, not a currently installable checkout.

## Which version should I use? / 版本选择

| Version | Purpose | Dependency |
| --- | --- | --- |
| v0.2 | Text-based directing, storyboard and editing workflow | Standalone skill |
| v0.3 | Storyboard, spatial continuity and optional Blender previs | Standalone skill |
| v0.4 | Eight professional roles, shared contracts and offline validation | Base package, includes legacy v0.3 |
| v0.5 | Creative rules, physical feedback, continuity and camera design | v0.4 base |
| v0.55 | Reference-image planning and validation extension | Compatible host integration required |
| v0.6 | Cinematic choreography and cumulative creative rules | v0.4 base, integration instructions |

v0.5 and v0.6 are incremental packages, not standalone installations. Do not blindly concatenate or overwrite versions.

## Quick start / 快速开始

### 1. Text-only creative planning

After the corresponding source archive is available, extract v0.3. Point an agent that supports Agent Skills at the complete `cinematic-storyboard` directory. Alternatively give a file-capable agent its `SKILL.md` and the referenced files. Keep the directory structure intact. Follow the specific agent host's skill discovery instructions.

Example task:

> Use the cinematic-storyboard skill. Adapt the following original scene into a film scene. Preserve the story facts and character motivations. Design the dramatic beats, blocking, shot list, camera movement, continuity, sound and editing. Deliver a readable storyboard and structured plan. Do not render or generate video without approval.

不需要本地 GPU 或视频模型即可进行文本分镜。普通聊天模型不会自动安装或执行本地 Skill 文件，必须由支持文件读取的 Agent 或宿主加载。

### 2. Eight-role workflow (v0.4)

After extracting the original v0.4 archive, open its package root and read `README.md` and `INTEGRATION.md`. With Python 3.10+:

```sh
python -B scripts/test_roles.py
python -B scripts/role_gate.py prepare examples/tasks/film-director.json examples/source.md > director-request.json
python -B scripts/role_gate.py validate examples/tasks/film-director.json examples/results/film-director.json --current-revision r01
```

The prepare command builds a request, not an inference result. Pass its messages to your configured model runner. The validate command checks the candidate contract; it does not establish artistic quality or verify actual media.

Register the eight role directories while preserving the shared and legacy folders. A host may reuse a single model across roles, construct independent contexts, and pass versioned outputs between stages. A production scheduler, persistent project state and tool permissions must be supplied by the host.

### 3. Blender and video integration

Start from the original package documentation. A compatible Blender environment, model runner and video-generation workflow must be configured independently. Validate coordinates, camera settings, asset availability and reference input capabilities before generating. No model weights, API credentials or production media are included by default.

## Expected outputs

- Script adaptation and dramatic beats
- Storyboards, camera coverage and blocking
- Actor, prop and scene continuity plans
- Sound and editing plans
- Structured candidate data and review findings

Keep planning, actual tool execution, rendered evidence and approved final output separate.

## License and status

Historical packages are research/prototype snapshots. Public visibility alone is not an open-source license. Check the applicable license and third-party rights before redistribution or reuse; no additional license grant is implied by this README. Release archives and their verified checksums will be listed when actually uploaded.
