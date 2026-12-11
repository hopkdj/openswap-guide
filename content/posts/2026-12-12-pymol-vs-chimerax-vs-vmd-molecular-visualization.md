---
title: "PyMOL vs ChimeraX vs VMD in 2026: Which Molecular Viewer Belongs on Your Server?"
date: "2026-12-12"
tags: ["structural-biology", "molecular-visualization", "pymol", "chimerax", "vmd", "scientific-computing"]
draft: false
cover: "/img/screenshots/chimerax-viewer.jpg"
description: "PyMOL, ChimeraX and VMD compared in 2026 for headless rendering, trajectory analysis and self-hosted figure pipelines, with real scripts and licensing constraints."
---

A structural biology group does not need one molecular viewer. It needs a **rendering pipeline**: 200 structures to render overnight for a supplement, twelve figures at 600 dpi for a manuscript, and a trajectory analysis that has to run on a node with no display, launched from a shell script, at 3 a.m.

That is where the choice between PyMOL, ChimeraX and VMD actually gets made — not in a feature checkbox table, but in whether the tool can run headless, be scripted reproducibly, and be installed on a shared server without a licensing surprise. All three render beautiful images; their operational characters are wildly different.

## TL;DR: three tools, three jobs

- **PyMOL** is the scripting workhorse. If you need the *same* figure reproduced deterministically from a script, 400 times, with exact camera and ray settings, PyMOL's `.pml` + Python API is still the most reliable path.
- **ChimeraX** has the best interactive analysis and the cleanest modern command language, and its offscreen rendering is genuinely good. Pick it when structures are large (mmCIF assemblies), when you need model-fitting against cryo-EM maps, or when users need a real GUI over X forwarding.
- **VMD** wins on trajectories. Nothing else handles multi-gigabyte molecular dynamics trajectories with Tcl scripting as comfortably, and its Tachyon renderer is fast at high resolution.
- **If you install exactly one thing on a compute node:** PyMOL open-source from conda-forge. It is the smallest, most scriptable, and easiest to containerise.

## Comparison table (live repository data, December 2026)

| | **PyMOL (open source)** | **ChimeraX** | **VMD** |
|---|---|---|---|
| Repo | `schrodinger/pymol-open-source` | `RBVI/ChimeraX` | Not on GitHub (UIUC distribution) |
| Stars | 1,791 | 300 | n/a |
| Last push | 2026-12-06 | 2026-12-11 | n/a (binary releases) |
| Source availability | Open-source codebase (custom PyMOL license) | Source available on GitHub | Not open source |
| Cost | Free builds; prebuilt incentive binaries need a licence for commercial use | Free for non-commercial use; commercial licence required | Free download for academic use |
| Scripting | `.pml` commands + full Python API | Command language + Python API | Tcl/Tk scripting |
| Headless | `pymol -cq script.pml` | `chimerax --nogui --offscreen --script` | `vmd -dispdev text -e script.tcl` |
| Rendering | Built-in ray tracer (CPU), high quality | Offscreen GPU/CPU rendering, `supersample` | Tachyon / OptiX (GPU) |
| Trajectory support | Limited (frame-by-frame) | Good (DCD, XTC, mmCIF) | **Best in class** |
| Cryo-EM map fitting | Plugin-dependent | Native, strong | Basic |
| Install on a server | conda-forge, containers | Vendor tarball, needs Qt libs | Vendor tarball, needs X libs |
| Best at | Deterministic batch figures | Modern analysis + large assemblies | MD trajectory analysis |

## Decision matrix

| Task | Tool | Why |
|---|---|---|
| 200 publication figures from 200 PDB files, overnight | PyMOL | Script stability and identical camera/ray settings per structure |
| Inspect a 2.5 MDa assembly from mmCIF | ChimeraX | Fast large-structure handling and assembly symmetry tools |
| Fit a model into a 3.2 Å cryo-EM map | ChimeraX | `fitmap` and `molmap` are first-class commands |
| Analyse 50 ns of GROMACS output, 500 frames | VMD | Trajectory streaming plus Tcl analysis loops |
| Web-facing static figure gallery | PyMOL renders + nginx | Simplest deterministic output format |
| Teaching session over SSH/X11 | ChimeraX or VMD | Interactive GUI works acceptably over forwarded X |
| Hydrogen-bond / contact statistics scripted | VMD | `measure hbonds`, `within` selections in Tcl |
| Reproducible figure for a paper's methods section | PyMOL | Script is the method; camera and ray flags are explicit |

## PyMOL — the deterministic renderer

PyMOL's open-source codebase is the version to install on servers. It lacks some of the polished incentive-build features, but it is free, scriptable, and identical across nodes — which is exactly what a figure pipeline needs.

```bash
# conda-forge build, the only sane way to get it on a headless node
micromamba create -y -p /opt/pymol -c conda-forge pymol-open-source
/opt/pymol/bin/pymol -cq --version
```

A production render is a Python script driven by PyMOL's own API, not a series of clicks:

```python
# render.py — run with: pymol -cq render.py -- --pdb 1a0m.cif --out fig1a.png
import sys
from pymol import cmd

args = sys.argv[1:]
opts = dict(zip(args[::2], args[1::2]))
pdb, out = opts["--pdb"], opts["--out"]

cmd.load(pdb, "struct")
cmd.hide("everything", "all")
cmd.show("cartoon", "all")
cmd.color("grey80", "all")
cmd.select("site", "byres (polymer within 5 of resn HEM)")
cmd.color("marine", "site")
cmd.set("cartoon_transparency", 0.15, "all")
cmd.set("ray_opaque_background", 0)
cmd.set("antialias", 2)
cmd.bg_color("white")
cmd.orient("site")
cmd.zoom("site", 6)
cmd.set("ray_trace_mode", 1)
cmd.ray(3200, 2400)
cmd.png(out, dpi=600)
```

```bash
# Deterministic batch: one process per structure, 8 at a time
ls structures/*.cif | xargs -P 8 -I{} bash -c '
  b=$(basename {} .cif)
  /opt/pymol/bin/pymol -cq render.py -- --pdb "{}" --out "figs/${b}.png"
'
```

Two operational notes that save days. First, `-c` (no GUI) plus `-q` (quiet) suppresses the banner that otherwise pollutes logs. Second, **pin the ray resolution in the script, not in a shell variable** — when someone re-runs the pipeline six months later with a different default, the figure silently changes size and the journal's production check fails.

PyMOL's weakness is trajectories. It can load multi-state files, but per-frame analysis across hundreds of frames is slow and awkward compared with VMD.

## ChimeraX — modern analysis, including maps

ChimeraX is where structure analysis has moved for cryo-EM and large complexes. Its command language is compact and readable, and crucially, every command works identically in the GUI and in `--nogui` scripts.

```bash
# Vendor Linux build; install under /opt and put the binary on PATH
tar -xzf UCSF-ChimeraX-*.tar.gz -C /opt
ln -s /opt/UCSF-ChimeraX/bin/ChimeraX /usr/local/bin/chimerax
chimerax --nogui --offscreen --script render.cxc
```

```
# render.cxc
open 1a0m
cartoon #1
color bychain #1
lighting soft
set bgColor white
graphics silhouettes true width 1.5
view #1 orient
save /data/figs/1a0m.png width 3000 height 2250 supersample 3
exit
```

![ChimeraX molecular graphics window with a rendered structure](/img/screenshots/chimerax-viewer.jpg "ChimeraX rendering a structure — the same command set works in the GUI and in headless scripts")

For cryo-EM work the map-fitting commands are the reason to choose it:

```
open 3j3y
open map.mrc
fitmap #2 inMap #3 resolution 3.2 placement srch 200
volume #3 level 0.02
```

**Licensing on a shared server is the trap here.** ChimeraX is free for non-commercial use, and commercial use requires a licence from UCSF. If your institution runs a shared node used by industry partners, confirm the terms before you make ChimeraX the default — and note that `--nogui` jobs still count as use.

## VMD — still the trajectory tool

VMD does not publish on GitHub; it is distributed as binaries from the University of Illinois. That makes it the least reproducible of the three to install, but for molecular dynamics analysis nothing else comes close: it streams trajectories rather than loading them, and Tcl gives you full control over per-frame analysis.

```bash
# Typical Linux install (vendor tarball), then headless analysis
vmd -dispdev text -e hbonds.tcl -args system.psf traj.xtc
```

```tcl
# hbonds.tcl — count protein-ligand hydrogen bonds per frame
mol new [lindex $argv 0] type psf
mol addfile [lindex $argv 1] type xtc waitfor all
set nf [molinfo top get numframes]
set sel [atomselect top "protein and within 4 of resname LIG"]
set out [open "hbonds.dat" w]
for {set i 0} {$i < $nf} {incr i} {
  $sel frame $i
  $sel update
  puts $out "$i [llength [lindex [measure hbonds 3.5 30 $sel] 0]]"
}
close $out
quit
```

Note `-dispdev text`: the most common VMD-on-a-server failure is a script that calls a rendering or display-dependent command and dies because no X display exists. Text mode is fine for analysis; if you need rendering, use Tachyon explicitly with `render Tachyon` and an external `tachyon` binary.

## Self-hosted figure service

A simple, durable pattern: a renderer container plus nginx serving the output directory. This is enough for a lab of 20 people and needs no scheduler integration.

```yaml
services:
  renderer:
    image: condaforge/miniforge3:latest
    container_name: mol-render
    volumes:
      - ./structures:/data/in:ro
      - ./figs:/data/out
      - ./render.py:/opt/render.py:ro
    working_dir: /data
    entrypoint: ["/bin/bash", "-lc"]
    command: >
      "micromamba create -y -p /opt/pymol -c conda-forge pymol-open-source >/dev/null &&
       for f in /data/in/*.cif; do
         b=$(basename \"$f\" .cif);
         /opt/pymol/bin/pymol -cq /opt/render.py -- --pdb \"$f\" --out \"/data/out/$b.png\";
       done"
    restart: "no"

  gallery:
    image: nginx:1.27-alpine
    container_name: mol-gallery
    ports:
      - "8090:80"
    volumes:
      - ./figs:/usr/share/nginx/html:ro
    restart: unless-stopped
```

For interactive sessions, keep ChimeraX and VMD installed natively with X forwarding — containers and OpenGL do not mix painlessly over SSH.

If you are generating the structures in the first place, the [GROMACS vs OpenMM vs NAMD comparison](../2026-06-10-self-hosted-molecular-dynamics-gromacs-openmm-namd-guide/) covers trajectory production, and the [RELION vs EMAN2 cryo-EM guide](../2026-06-09-self-hosted-cryo-em-image-processing-relion-eman2-guide/) covers the maps you would fit into. For browser-based sharing instead of static images, the [MolStar vs 3Dmol.js vs NGL viewer comparison](../2026-06-09-self-hosted-molecular-visualization-molstar-3dmoljs-nglview-ngl/) is the web-side counterpart to this article.

## Where molecular visualization pipelines break

1. **Ray-tracing at poster resolution on a login node.** A 6000×4500 ray trace can consume several GB of RAM and minutes of CPU; run it on a compute node or container, never on a shared login host.
2. **Assuming PyMOL incentive and open-source renders match.** Ray-tracing modes and some shaders differ. If figures must match a previously published style, pin the exact build.
3. **Forgetting `pdb2pqr`-style protonation before H-bond analysis.** VMD will happily count bonds on a structure with no hydrogens and report zero.
4. **Unwrapped trajectories.** Run `pbc wrap -centersel "protein" -compound residue` before any distance measurement, or your contacts jump across the box.
5. **Mutating mmCIF assemblies into PDB format.** Chain IDs and symmetry operators get lost; load mmCIF natively in ChimeraX.
6. **Treating GUI state as a method.** If the figure was made by clicking, it is not reproducible. Every production figure should be a script in version control.

## FAQ

### Can I run ChimeraX and VMD fully headless on a cluster?

Yes for ChimeraX via `--nogui --offscreen --script`, and yes for VMD analysis via `-dispdev text`. Both need their vendor runtimes present (Qt for ChimeraX, X libraries for VMD) even in headless mode, so install the full package rather than stripping dependencies.

### Is PyMOL open-source free for commercial use?

The open-source codebase is freely available, but Schrödinger's prebuilt incentive binaries require a licence for commercial use. Many companies build the open-source version themselves or install it from conda-forge; check your organisation's policy rather than assuming the conda package settles the licensing question.

### Which tool should I use for a 3-million-atom complex?

ChimeraX. It handles large mmCIF assemblies with better memory behaviour and provides symmetry and assembly expansion commands. PyMOL can open the file but becomes sluggish for interactive work at that scale, and ray tracing may exceed memory on a 32 GB node.

### Do I need a GPU for publication-quality renders?

Not for PyMOL's CPU ray tracer or ChimeraX's CPU path. VMD's OptiX renderer benefits substantially from a GPU, and Tachyon is CPU-based. For a few dozen figures, CPU rendering on a normal compute node is entirely adequate.

### How do I keep figures reproducible across a lab?

Three things: pin the tool build (conda environment file or container image digest), keep the render script in version control alongside the structure files, and fix output resolution, background and ray settings in the script. The most common reproducibility failure is an unpinned build combined with hand-adjusted lighting.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "PyMOL vs ChimeraX vs VMD in 2026: Which Molecular Viewer Belongs on Your Server?",
  "description": "PyMOL, ChimeraX and VMD compared in 2026 for headless rendering, trajectory analysis and self-hosted figure pipelines, with real scripts and licensing constraints.",
  "datePublished": "2026-12-12",
  "dateModified": "2026-12-12",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
