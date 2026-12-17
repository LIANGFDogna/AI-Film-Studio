# AI Film Studio

> **Current recommended version / 当前推荐下载版本：AI-Film-Studio-V0.8-Full**
>
> **New users should download the complete standalone package directly: `AI-Film-Studio-V0.8-Full-Complete.zip`.** It is the consolidated full package. You do not need to install v0.2, v0.3, v0.4, v0.5, v0.55, v0.6 or v0.65 first, and you do not need any incremental update package.
>
> Download the full ZIP, extract it, and install the complete `AI-Film-Studio-V0.8-Full` folder. Do not install individual subfolders.

A modular film-production skill framework for AI agents and local language models.

面向小说、剧本和虚拟电影制作的专业 Skill 体系。支持导演、编剧、美术、表演与动作、摄影、剪辑、声音及审片的分工协作。

> **Release status / 发布状态:** V0.8 Full is the current recommended consolidated package. Older v0.2–v0.6 packages are historical versions; v0.5/v0.55/v0.6 were incremental in their original release sequence and are not prerequisites for V0.8 Full. The complete V0.8 archive is named `AI-Film-Studio-V0.8-Full-Complete.zip`.

## Which version should I use? / 版本选择

| Version | Purpose | Dependency |
| --- | --- | --- |
| **V0.8 Full** | **Current recommended complete standalone package; consolidated install, no historical upgrade chain** | **Standalone full package** |
| v0.2 | Text-based directing, storyboard and editing workflow | Historical standalone skill |
| v0.3 | Storyboard, spatial continuity and optional Blender previs | Historical standalone skill |
| v0.4 | Eight professional roles, shared contracts and offline validation | Historical base package |
| v0.5 | Creative rules, physical feedback, continuity and camera design | Historical incremental package |
| v0.55 | Reference-image planning and validation extension | Historical extension |
| v0.6 | Cinematic choreography and cumulative creative rules | Historical incremental package |

**For new installations, use V0.8 Full only.** Do not install older packages first or combine historical packages manually.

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

Historical packages are research/prototype snapshots. Public visibility alone is not an open-source license. Check the applicable license and third-party rights before redistribution or reuse; no additional license grant is implied by this README. The V0.8 Full package is the recommended consolidated distribution. Its archive should be distributed as the complete ZIP named above.
