<!-- SECOURSES:START -->
<div align="center">

# Prebuilt PyTorch Packages: detectron2 and PyTorch3D Wheels for pip

**A pip package index with ready wheels of PyTorch libraries that need compiling, such as detectron2 and PyTorch3D, for many PyTorch and CUDA versions on Windows and Linux.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [MiroPsota/torch_packages_builder](https://github.com/MiroPsota/torch_packages_builder)

Some PyTorch libraries contain custom GPU code and have to be compiled for each PyTorch and CUDA version. This project by MiroPsota builds them on GitHub and publishes an index, so one pip command installs the right wheel. This copy covers PyTorch 1.11 to 2.5.1.

SECourses also compiles its own wheels, with Flash Attention and xFormers for newer versions. They are in the related posts.

## 📖 Guides on furkangozukara.com

- [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/): Fix CUDA and C++ build errors in Python AI apps on Windows: set up Visual Studio, MSVC, CUDA 13.1 and 12.9.1, cuDNN, Python and PATH order the right way.
- [AI Requirements Installer for Windows and Ubuntu: Python, CUDA and C++ in One Run](https://furkangozukara.com/guides/ai-requirements-installer-windows-ubuntu/): The AI requirements installer sets up Windows or Ubuntu for local AI apps in one run: Python 3.10-3.14, CUDA 12.9 and 13.2, cuDNN 9.20, C++ tools and FFmpeg.
- [PC Setup, CUDA and Troubleshooting](https://furkangozukara.com/topics/pc-setup/): Make your PC AI-ready: the Windows and Ubuntu requirements installers, fixes for CUDA and C++ build errors, pre-compiled libraries, Hugging Face errors and installation tips.

## 🧩 Related SECourses apps and posts

- **[Pre-Compiled Flash Attention & xFormers Wheels + CUDA Archs Guide](https://www.patreon.com/posts/159064759)**: Pre-compiled AI library wheels for Windows and Linux, such as Flash Attention 2.8.4 for Torch 2.11 and CUDA 13, built with the right CUDA archs for each GPU. ([guide](https://furkangozukara.com/apps/pre-compiled-flash-attention-xformers-wheels-cuda-archs-guide/))
- **[CUDA and C++ Tools Compiling Errors: Windows Fix Guide for AI Apps](https://www.patreon.com/posts/111553210)**: CUDA and C++ build errors in Python AI apps are solved once and for all: set up Visual Studio, CUDA 13.1 and 12.9.1, cuDNN, FFmpeg and TensorRT on Windows. ([guide](https://furkangozukara.com/apps/cuda-and-c-tools-compiling-errors-windows-fix-guide-for-ai-apps/))
- **[AI Requirements Installers: 1-Click Windows & Ubuntu PC Setup](https://www.patreon.com/posts/172290854)**: AI Requirements Installers make a Windows or Ubuntu PC ready for local AI apps: NVIDIA driver, Python 3.10 to 3.14, CUDA 13.2, cuDNN 9.20 and C++ tools. ([guide](https://furkangozukara.com/apps/ai-requirements-installers-1-click-windows-ubuntu-pc-setup/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Torch Packages Compiler Repository

This repository serves as a comprehensive toolset for building and indexing PyTorch-based packages with custom ops. It includes two primary GitHub workflows:

1. **PyTorch Packages Builder Workflow:**
   - Automates the building of PyTorch-based packages with custom ops on common architectures.
   - Publishes the built packages on GitHub releases.

2. **PEP 503 Compliant Package Index Builder Workflow:**
   - Creates a PEP 503 compliant package index.
   - Publishes the index using GitHub Pages for seamless integration with pip.

## Usage with Pip

### Using the Entire Package Index

To utilize the complete package index from this repository, add the following to your `pip install` command:

```bash
pip install --extra-index-url https://miropsota.github.io/torch_packages_builder <your package list>
```

### Using Specific Package Links

If you only need links for specific packages, add the following to your `pip install` command:

```bash
pip install --find-links https://miropsota.github.io/torch_packages_builder/<pep 503 normalized name> <your package list>
```

For example:

```bash
pip install --find-links https://miropsota.github.io/torch_packages_builder/detectron2/ <your package list>
```

### Local Installation

You can also download a package and install it locally:

```bash
pip install <abs or rel path>
pip install --find-links <abs or rel dir path> <rel path of the package with respect to the directory>
```

Make sure to include the full version, including the local version identifier (part after `+`). The repository follows this version template:

```bash
<package_name>-<version>+<OPTIONAL_commit_hash>pt<PyTorch_version><compute_platform>
```

Where `<compute_platform>` is, as in PyTorch, one of `cpu`, `cu<CUDA_version>`, `rocm<ROCM_version>`.

### Example Package Install Lines

```bash
detectron2==0.6+864913fpt1.11.0cpu
pytorch3d==0.7.6+pt2.2.1cu121
```

## Supported combinations

Tested with PyTorch `1.11.0` - `2.5.1` and their respective compute platforms and supported OSes, with an exception for `cu102` on Windows (no VS 2017 on the GH `windows-2019` runner), and the `rocm` platform.

## Pitfalls

- **No Support for Pip Cache:**
  `pip` relies on http cache, and GitHub generates on-the-fly redirections for release links, so they are probably not playing nicely together.

## Credits

A huge thanks to <https://github.com/rusty1s/pytorch_cluster>
