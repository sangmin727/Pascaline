# Pascaline

A general finite-element program for elastic and elastic–plastic analysis, with two strengths: it designs the mesh at a crack tip by itself, and an LLM can drive every step.

Draw the outline and the crack line: Pascaline builds the spider web at the tip and fits it into the mesh around it, in free faces, structured faces and along 3-D crack fronts. Connect an LLM application through the built-in MCP server, or type your request in the Assistant panel, and watch the model being built, meshed and solved. J, K, T and C(t) along every crack, on your own computer, with no licence server.

**[Download Pascaline 1.4.5 for Windows](../../releases/latest)** (287 MB zip, Windows 10 or 11, 64-bit) · [Website](https://sangmin727.github.io/Pascaline/)

## Crack-tip meshes it designs by itself

A crack needs a focused mesh at its tip: rings of elements around it, the first ring collapsed onto the tip with
quarter-point nodes, so that the stresses follow the singular field. It is usually drawn by hand, with partitions and
seeds around every tip. In Pascaline the model holds only the outline and the crack line; the spider web is the crack's
meshing technique, generated when the part is meshed and fitted into whatever surrounds it.

| Where | How the web is fitted |
|---|---|
| **Free faces** (any shape) | The web is cut out at the tip, the face's edges are seeded from a size field that grows away from it, and the rest is filled front by front with points aligned to the boundary and the crack lines; the triangles pair into nearly square quadrilaterals, smoothed without ever inverting an element. |
| **Structured faces** | The mesh stays as it is. Only the elements around the tip are replaced (typically 1 to 4 % of the face): by an O-grid box whose outline meets the web's outer ring node to node where the crack follows the element rows, or by a small free-mesh patch where it does not. |
| **3-D crack fronts** (surface, corner, embedded) | A crack block sweeps the focused section along the elliptical front, its core sized by the front's local curvature, and is tied into the brick mesh around it. |

Accuracy: K within 0.013 % of Tada for a centre crack (a/W = 0.2 to 0.6) with about 1,100 nodes; K changes by 0.02 %
as the web radius goes from 0.05 to 0.3 of the crack length. `crack_tip_mesh(crack, refine=2)` doubles the rings, the
elements per 90° and the elements along the front, and leaves the global mesh as it is.

## One set of commands for you, your scripts and your LLM

Every operation, from a sketch line to K along a crack front, is a command registered once, with its description and a JSON schema of its parameters. That one registration gives the Python commands of the Script board, the tools of the MCP server and the tools of the Assistant. Regions are named by conditions such as `x == 381`, cracks by their orientation, and a refused command says what to do instead.

| Interface | What it gives |
|---|---|
| **MCP server** (52 tools, stdio) | For Claude Desktop, Claude Code, Codex, Gemini CLI and other MCP clients. With a Pascaline window open, the client works on the model it shows, each change one undo step; `render_view` returns a picture of the viewport. Without a window, the tools work on a model of their own. |
| **Assistant panel** | In the program's window, with Claude, Gemini or an OpenAI-compatible service. Each tool call is shown with its result; jobs, files, deletions and new models wait for your Approve. Your API key stays on your computer, and every chat is logged there. |
| **Script board** | A Python console on the model in the window. Every change, typed, sent by an MCP client or called by the Assistant, is appended to the model's journal as Python, which replays the model. |

Connect an MCP client (package unzipped to `C:\Pascaline`; the server finds a running Pascaline window by itself):

```bash
claude mcp add fracturefe -- "C:\Pascaline\python\python.exe" -m fefrac.mcp_server
```

```json
{
  "mcpServers": {
    "fracturefe": {
      "command": "C:\\Pascaline\\python\\python.exe",
      "args": ["-m", "fefrac.mcp_server"]
    }
  }
}
```

```toml
# Codex: .codex\config.toml in your user folder
[mcp_servers.fracturefe]
command = 'C:\Pascaline\python\python.exe'
args = ["-m", "fefrac.mcp_server"]
```

The JSON goes into `claude_desktop_config.json` (Claude Desktop) or `.gemini\settings.json` (Gemini CLI).

**Made for a model that makes mistakes:** a data check before every job (unrestrained rigid-body motions, symmetry conditions that do not fit their faces, loads on symmetry faces, conditions on crack faces); refusals that name the fix; an approval card listing material, conditions, loads, crack and mesh before a job runs; a summary of the current model with every request; a tool that fails three times in a request is blocked. Tested with a scripted MCP benchmark (54 checks) and an Assistant evaluation of 20 messages typed as a user would (20/20); Codex, Gemini and Nemotron have driven it in recorded tests.

## A general finite-element program

Static problems in 2-D parts (plane stress, plane strain, axisymmetric) and 3D parts, at small strain or in large
deformation. Materials: elastic (isotropic, orthotropic, anisotropic) and elastic–plastic (Mises and combined
isotropic–kinematic hardening, deformation plasticity, Drucker–Prager, pressure-dependent plasticity from test curves),
with power-law creep and rubber hyperelasticity as well; models of your own come in as behavior cards. On every crack:
J, K_I/K_II/K_III, the T-stress and C(t), with crack-face pressure, temperatures, residual stresses and body forces in
the integrals.

## From a sketch to K along the front

The window is organised in modules, in the order a model is built. Every step is also a Python command, so a model made with the mouse can be replayed and varied in a script.

| Module | What it does |
|---|---|
| Part | Sketch the section with constraints and dimensions, then extrude or revolve it into a 3D part. |
| Property | Materials, from linear elastic to plasticity, creep and rubber, and the sections that use them. |
| Step | Static, large-deformation and creep steps, with J, K, T and C(t) requested per crack. |
| Interaction | Through cracks, and surface, corner and embedded cracks in 3D parts; couplings and reference points. |
| Load | Pressure, also on the crack faces, tractions, forces, body loads and temperatures; symmetry and displacement conditions. |
| Mesh | Seeds, structured and free meshes, and the focused crack-tip mesh built around each crack. |
| Job | A data check that also finds unrestrained rigid-body motions, then the analysis in the background. |
| Visualization | Contours, cuts through the part, mirrored views, K along the front, and handbook solutions for comparison. |

## What is inside

**Cracks and their meshes**
- Spider-web meshes at 2-D and axisymmetric crack tips, also inserted into structured faces
- Crack blocks for semi-elliptical surface, corner and embedded cracks, tied into the brick mesh
- Pipes, vessels and elbows as revolved parts, with axial and circumferential cracks named by their orientation
- Several cracks in one part, close part-through cracks included

**Materials and analyses**
- Isotropic, orthotropic and anisotropic elasticity
- Behavior cards: Mises and combined isotropic–kinematic hardening, deformation plasticity, Drucker–Prager, pressure-dependent plasticity from test curves, power-law creep, and seven hyperelastic forms
- Cards of your own, imported after a check of the model on one material point
- Large deformation, and creep steps with automatic time increments

**Handbook, results and scripts**
- A handbook of 12 closed-form K solutions: evaluate one, build its model, or compare a finished job with the solutions that apply; for you and as tools for the LLM
- A results database per job (SQLite), with J, K and T along each front, read in the window, by commands or by SQL
- Python commands with a replayable journal, a script board in the window, and a Python interface for scripts of your own

## Checked against known answers

Each release is run through a benchmark manual: problems with closed-form solutions, published benchmark targets and handbook values, each with a stated tolerance. For 1.4.5: **37 cases, 109 checks, all passed**. A selection:

| Problem | Reference | Reference value | Pascaline | Difference |
|---|---|---:|---:|---:|
| Crack in a large plate under tension, K<sub>I</sub> | Exact | 177.245 MPa√mm | 177.249 | +0.002 % |
| Penny-shaped crack, K<sub>I</sub> | Sneddon, exact | 112.84 MPa√mm | 112.81 | −0.02 % |
| Embedded elliptical crack, K<sub>I</sub> at φ = 90° | Irwin, exact | 146.36 MPa√mm | 146.41 | +0.04 % |
| Two collinear cracks, inner tips, K<sub>I</sub> | Westergaard, exact | 185.75 MPa√mm | 185.82 | +0.04 % |
| Elliptic membrane, σ<sub>yy</sub> at D | NAFEMS LE1 target | 92.7 MPa | 92.81 | +0.12 % |
| Plate with a hole, stress concentration | Kirsch, exact | 3.000 | 3.004 | +0.14 % |
| Fully plastic J, double-edge cracked plate, h<sub>1</sub> (n = 5) | EPRI handbook | 1.17 | 1.168 | −0.20 % |
| Rubber strip in pure shear, J at stretch 1.3 | Rivlin and Thomas | 2.7923 N/mm | 2.7910 | −0.05 % |
| Cantilever with large deflection, tip deflection | Elastica | 0.30172 L | 0.30161 L | −0.04 % |

The manual is in the download (`docs\benchmarks\index.html`); each case lists its model, its reference, the tolerance and the files to reproduce it.

## Install

1. **Unzip the download to a short path, such as `C:\Pascaline`.** Some bundled files have long names; a folder path longer than about 85 characters is too long for Windows to unpack them.
2. **Start `Pascaline.exe`.** The program is not code-signed, so Windows may show a SmartScreen notice the first time: choose *More info*, then *Run anyway*.
3. **Open an example and run it.** *File ▸ Open Example…* opens a cracked plate, a pipe or a part-through crack; in the Job module, submit its job and open the results.
4. **Connect an LLM.** For the Assistant, open its panel at the bottom of the window, choose *Settings…*, then the provider, the model and your API key. For an MCP client, add the server as shown above.

Check the download in PowerShell, in the folder of the zip; the printed hash must equal the SHA-256 given in the release notes:

```powershell
(Get-FileHash .\Pascaline-1.4.5-win64.zip -Algorithm SHA256).Hash
```

| Requirement | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Window | The WebView2 runtime that comes with Windows 10 and 11; without it the program opens in Microsoft Edge |
| Disk | About 840 MB unpacked |
| Memory | 8 GB for 2-D models and small 3-D models; about 16 GB for a 3-D crack model with half a million unknowns |
| Included | Python 3.14 with NumPy, SciPy and Matplotlib, a multithreaded sparse direct solver, the MCP server, and the Assistant's clients for Claude and Gemini |
| LLM | For the Assistant, an API key of Anthropic, Google or an OpenAI-compatible service; for MCP, any MCP client. Pascaline itself runs without either. |

The Python source of the program is in the package (`fefrac\`, `fefrac_pre.py`, `fefrac_view.py`); `README.md` in the package is the user guide.

## Licence

Pascaline is free software under the [MIT License](LICENSE). The components shipped with it (Python and its packages, the WebView2 libraries) keep their own licences, listed in `THIRD-PARTY-NOTICES.txt` in the download. Intel's OpenMP runtime included there may not be reverse engineered, decompiled or disassembled.

The name comes from Blaise Pascal's calculating machine of 1642. Its geared wheel is the logo: the spokes and rings of a wheel are those of a crack-tip mesh, with a crack running into the hub.

## Trademarks

NAFEMS is a trademark of NAFEMS Ltd. Intel and oneMKL are trademarks of Intel Corporation. Microsoft, Windows, Edge and WebView2 are trademarks of Microsoft Corporation. Claude is a trademark of Anthropic, Gemini of Google LLC, OpenAI and Codex of OpenAI, NVIDIA and Nemotron of NVIDIA Corporation. Other names may be trademarks of their owners. They are named to describe compatibility and sources; Pascaline is not affiliated with, endorsed or certified by any of them.
