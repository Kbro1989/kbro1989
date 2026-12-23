# PORTFOLIO_CONTEXT — Kbro1989 / Pick of Gods

**Purpose.** Persistent context for this portfolio: identity, verified chronology, the 2026-11-19 merge reconstruction, and the 188-entry repository index.
**Status.** Untracked working file, not committed. It is a context artifact, not a claim about the public README.

**Provenance legend**

- **VERIFIED** — read directly from this repository's git objects or working tree during this session.
- **REPORTED** — carried from the attached analysis or earlier discussion; not re-verified here.
- **NOT VERIFIED** — cannot be established from the available objects.

---

## 1. Identity and ecosystem

**REPORTED.** Kbro1989 (GitHub) / Kristain33rs (Cloudflare, account `6872653edcee9c791787c1b783173793`, `kristain33rs@gmail.com`). Identities in circulation: Pick of Gods, CelestialArtisanBot, Kbro1989.

Sovereign stack: King Wen (read-only canonical state machine) | OpenJarvis (live working tree) | voicebox | Megatron-LM-review | Open Design | POG2/POG3 | CHROMANNUMBER.

Standing boundaries that must survive any summary (REPORTED):

| Boundary | Required treatment |
| --- | --- |
| King Wen recovery tooling | Separate from runtime until verification gates are satisfied |
| quantum-synthesis CPD audit | Independent lab; not the production repo and not a clone of it |
| Hermes | Independent agent/runtime exploration |
| OpenJarvis | Separate project, not a POG2 component |
| Blender / Godot / USD / PLY / OBJ | Separate workflows and artifact provenance |
| Repository merges | Never infer authorization from a merge's existence |
| Evidence | Never promote proposed architecture to verified implementation |
| Historical artifacts | Preserve original and reconstructed versions separately |

---

## 2. Verified chronology

`git log --all` on `Kbro1989/kbro1989` at HEAD `1e57e5d` — 20 commits.

| Commit | Date (ISO) | Subject | Note |
| --- | --- | --- | --- |
| `92a1704` | 2026-11-22 06:18:14 -0600 | Update total repositories count in README |  |
| `52ce12d` | 2026-11-19 16:13:10 -0600 | Fix HTML tags in README.md |  |
| `2f49925` | 2026-11-19 16:11:27 -0600 | Modify details section for repository inventory |  |
| `f27a3fc` | 2026-11-19 16:10:18 -0600 | Update repository count in README.md |  |
| `1e57e5d` | 2026-11-19 13:26:19 -0600 | update |  |
| `f87a708` | 2026-11-19 13:11:34 -0600 | readme.md updated |  |
| `2f03f2b` | 2026-11-19 11:44:39 -0600 | Merge branch 'main' of github.com:Kbro1989/kbro1989 | merge; parents 16c0d61 + b550d74 |
| `16c0d61` | 2026-11-18 23:22:24 -0600 | Updated profile README.md to present state. |  |
| `b9e4d7d` | 2026-10-04 22:56:00 -0500 | Add ALL-FILES.md: machine-readable file inventory |  |
| `b550d74` | 2026-09-03 03:49:45 -0500 | Update description of NorfolkNChance Forks |  |
| `cea391c` | 2026-07-30 04:07:32 -0500 | Update README.md |  |
| `8cc8ae0` | 2026-07-22 11:12:17 -0500 | docs: update repository map and domain counts |  |
| `716e876` | 2026-07-22 00:18:22 -0500 | ```markdown chore: update README with repository count and new forks |  |
| `1d7c151` | 2026-07-14 13:50:56 -0500 | Add Hermes Agent service-point and continuous kanban/cron loop fact |  |
| `edb55f9` | 2026-07-13 06:19:30 -0500 | Fix link formatting for rsmv in README.md |  |
| `b8f0944` | 2026-07-08 13:40:20 -0500 | docs: add measured workspace footprint from folder properties |  |
| `451f7df` | 2026-07-08 13:08:42 -0500 | docs: add deployed apps to repository map |  |
| `6a07eb4` | 2026-07-07 20:58:44 -0500 | Update README.md |  |
| `8312c63` | 2026-07-06 15:08:16 -0500 | feat: update profile README - Sovereign Stack 14-domain layout |  |
| `4733fd4` | 2026-07-06 15:02:26 -0500 | Initial commit |  |

The only merge in this list is `2f03f2b`. Its second parent `b550d74` is from 2026-09-03, not a November branch tip.

---

## 3. The 2026-11-19 merge — verified reconstruction

**Commit.** `2f03f2b4ad6bebf26a4e37cee5dc17c29ec182db` — "Merge branch 'main' of github.com:Kbro1989/kbro1989", 2026-11-19 11:44:39 -0600.

**Parents.**

- First: `16c0d61116633a63db96d3a40df55e25e25057f` — "Updated profile README.md to present state.", 2026-11-18 23:22:24 -0600
- Second: `b550d74e33287807fe3459a7951f1e870310e459` — "Update description of NorfolkNChance Forks", 2026-09-03 03:49:45 -0500

**Files recorded in the merge.**

| File | Change |
| --- | --- |
| `.gitignore` | +4102 |
| `EVIDENCE_MATRIX.md` | +103 |
| `README.md` | +237 / -43 |
| `fix_conflicts.py` | +79 |

Totals: 4,521 insertions, 43 deletions.

**README at the three relevant commits.**

| Commit | Role | Lines | Inventory entries | Self-audit section | NorfolkNChance mentions |
| --- | --- | ---: | ---: | --- | ---: |
| `16c0d61` | first parent | 584 | 188 | present (line 363) | — |
| `b550d74` | second parent | 312 | 0 | absent | — |
| `2f03f2b` | merge result | 778 | 188 | absent | 8 |

**Diff facts (VERIFIED).**

- `16c0d61..2f03f2b` on `README.md`: +237 / -43, and the diff contains the deletion of the `## **What I would change before publishing**` heading (diff line 341).
- `b550d74..2f03f2b` on `README.md`: +707 / -241 — the second parent predates the inventory footer entirely.

**When the 62/126 value appeared (VERIFIED).** `16c0d61` and `2f03f2b` both carry `57 Source + 131 Forked`. The `62 Source + 126 Forked` value first appears in `f87a708` (2026-11-19 13:11, "readme.md updated"), after the merge, and is still present at `1e57e5d`. The merge itself did not introduce the classification mismatch.

**`fix_conflicts.py` (committed in the merge).** Docstring: "Resolve merge conflict blocks in README.md by keeping the HEAD (ours) side." The replacement takes `lines[i+1 : eq]` — the text between `<<<<<<< HEAD` and `=======` — and discards everything through `>>>>>>>`. That is a mechanical ours-side policy, not a semantic reconciliation of both sides.

**What is proven.**

- The merge tree does not contain the self-audit section; the first parent did; the second parent never did.
- The merge result carries the second parent's NorfolkNChance content (8 mentions) and the 188-entry footer.
- The removal appears as a deletion in the first-parent diff.

**What is not proven by this alone.**

- Whether `fix_conflicts.py` was executed after the merge, or whether the section was lost inside an ordinary conflict resolved to the incoming side. Commit metadata does not record script execution.
- A complete hunk-by-hunk list of incoming material discarded. That requires replaying both parents' READMEs through the merge and conflict rules.

**Recoverability (VERIFIED).** The November 18 README remains in the object database as `16c0d61:README.md` — 584 lines, self-audit at line 363. The removed text can be restored locally without network access, provided that object is not garbage-collected.

---

## 4. `ALL-FILES.md` (commit `b9e4d7d`, 2026-10-04)

**VERIFIED.** The file contains a one-entry snapshot — "# kbro1989 — Full File Inventory", "**Total entries:** 1", "`./README.md`" — not a repository inventory. Its title overstates its content. The commit message calls it a machine-readable file inventory; the artifact does not match that description.

---

## 5. 188-entry lineage index (current working tree)

Source: the `README.md` footer, entries `001`–`188`. The numbered ranges are 001–057 for `[S]` and 058–188 for `[F]`, i.e. **57 source + 131 forks = 188**. The footer's `SUMMARY:` line says "62 Source [S] + 126 Forked [F] = 188" — that classification does not match the numbered ranges (57 + 131). The ranges are what the entries actually enumerate.

### 5.1 Source repositories — 001–057 (57)

| # | Class | Repository | Upstream | Tags |
| :---: | :---: | --- | --- | --- |
| 001 | Source | POG2 | — | Public · HTML |
| 002 | Source | KING-WEN-I-CHING-IMMUTABLE-TABLES | — | Public · Python |
| 003 | Source | crimson-mode-81d1 | — | Public · JavaScript |
| 004 | Source | off-line-shap-e | — | Public |
| 005 | Source | Browder-Broder-er--Family-Tree | — | Public · HTML |
| 006 | Source | RS3Bplugins | — | Private · Lua |
| 007 | Source | KW-K2 | — | Public · HTML |
| 008 | Source | MHD-Propulsion-Controller-Simulator-main | — | Public · JavaScript |
| 009 | Source | king-wen-legal | — | Public · HTML |
| 010 | Source | Alt-1_Helper-Bridge | — | Public · HTML |
| 011 | Source | kingwen-oracle | — | Public · HTML |
| 012 | Source | kbro1989 | — | Public |
| 013 | Source | RUNESCAPE-WIDGETS | — | Public · HTML |
| 014 | Source | CfOllama | — | Public · TypeScript |
| 015 | Source | Willow-AI-Coding-Playground | — | Public · TypeScript |
| 016 | Source | King-Wen-Worker | — | Public |
| 017 | Source | I-Ching_Oracle | — | Public · TypeScript |
| 018 | Source | MHD-Propulsion-Controller-Simulator | — | Private · TypeScript |
| 019 | Source | Video-Automation-Remotion | — | Public · TypeScript |
| 020 | Source | willow-ai-game-dev | — | Public · TypeScript |
| 021 | Source | willow-ai-game-dev-hybrid | — | Public · TypeScript |
| 022 | Source | Ultimate-Kirby- | — | Public |
| 023 | Source | rscaievolution-png | — | Public · JavaScript |
| 024 | Source | rsc-globe1-pure | — | Public · JavaScript |
| 025 | Source | rsc-dashboard | — | Public · HTML |
| 026 | Source | rs3DiscAlt1HelperMemory | — | Public · JavaScript |
| 027 | Source | rs3-discord-bot | — | Public |
| 028 | Source | Rs3-ai-api | — | Public · JavaScript |
| 029 | Source | Pog2-Guttenberg- | — | Public |
| 030 | Source | Pog2-Data | — | Public |
| 031 | Source | Pog2-Core | — | Public · TypeScript |
| 032 | Source | Pog2-Atlas | — | Private |
| 033 | Source | POG-CLI-CODER | — | Public · JavaScript |
| 034 | Source | Pick_Of_Gods | — | Public · Python |
| 035 | Source | pick-of-gods | — | Public · JavaScript |
| 036 | Source | Kbro1989.github.io | — | Public · The Unlicense |
| 037 | Source | hello-ai | — | Public · JavaScript |
| 038 | Source | elderscape-modeleditor | — | Public · HTML |
| 039 | Source | hello-ai-worker-rsmv | — | Public |
| 040 | Source | ElderScape | — | Public · JavaScript |
| 041 | Source | Elder-Scape | — | Public · HTML |
| 042 | Source | D-sovereign- | — | Public · TypeScript |
| 043 | Source | Color-by-number | — | Public · TypeScript |
| 044 | Source | cloudflare-code-agent | — | Public · TypeScript |
| 045 | Source | CelestialArtisanBot | — | Public · Boost Software License 1.0 |
| 046 | Source | bot.ps1 | — | Public · JavaScript |
| 047 | Source | Bathospire-Professor- | — | Public · TypeScript |
| 048 | Source | astro-blog-starter-template | — | Public · Astro |
| 049 | Source | Antigravity-Ultimate | — | Public · JavaScript |
| 050 | Source | ai-image-model | — | Public |
| 051 | Source | ai-game-studio | — | Public · TypeScript |
| 052 | Source | openrsc-vinilla | — | Public · JavaScript |
| 053 | Source | 2026-creative-strategy-summit | — | Public · HTML |
| 054 | Source | Pog2-Pedagogy | — | Public |
| 055 | Source | Willow-AI-Coding-Playground. | — | Public |
| 056 | Source | eldesrscape-modelviewer | — | Public |
| 057 | Source | models | — | Private |

### 5.2 Forked repositories — 058–188 (131)

| # | Class | Repository | Upstream | Tags |
| :---: | :---: | --- | --- | --- |
| 058 | Fork | trureturing | the-omega-institute/trureturing | Public · Lean |
| 059 | Fork | graphify | Graphify-Labs/graphify | Public · Python |
| 060 | Fork | unsuper_tts_asr | RayeRen/unsuper_tts_asr | Public · HTML |
| 061 | Fork | multilingual-kd-pytorch | RayeRen/multilingual-kd-pytorch | Public · Python |
| 062 | Fork | fastspeech-poster | RayeRen/fastspeech-poster | Public |
| 063 | Fork | data-mining-python | RayeRen/data-mining-python | Public · HTML |
| 064 | Fork | ml-for-3d-course | huggingface/ml-for-3d-course | Public · MDX |
| 065 | Fork | OpenJarvis | open-jarvis/OpenJarvis | Public · Python |
| 066 | Fork | pygraphviz | pygraphviz/pygraphviz | Public · Python |
| 067 | Fork | rs3-Watchdog | GrynjolfLabs/rs3-Watchdog | Public · Lua |
| 068 | Fork | rsmv | skillbert/rsmv | Public · TypeScript |
| 069 | Fork | maya-usd | Autodesk/maya-usd | Public · Wolfram Language |
| 070 | Fork | quantum-simulation | rasidi3112/quantum-simulation | Public · Python |
| 071 | Fork | hyperframes | heygen-com/hyperframes | Public · TypeScript |
| 072 | Fork | remotion | remotion-dev/remotion | Public · TypeScript |
| 073 | Fork | react-spring | pmndrs/react-spring | Public · TypeScript |
| 074 | Fork | pixijs | pixijs/pixijs | Public · TypeScript |
| 075 | Fork | alt1 | skillbert/alt1 | Public · TypeScript |
| 076 | Fork | libZotero | fcheslack/libZotero | Public · JavaScript |
| 077 | Fork | Token-Print | Sudharsanselvaraj/Token-Print | Public · TypeScript |
| 078 | Fork | cookbook | google-gemini/cookbook | Public · Jupyter Notebook |
| 079 | Fork | runelite-watchdog | adamk33n3r/runelite-watchdog | Public · Java |
| 080 | Fork | prompt2rig | blendi-remade/prompt2rig | Public · JavaScript |
| 081 | Fork | entity-hider | Rcm37/entity-hider | Public · Lua |
| 082 | Fork | job-gauges-official-api | NadyaNayme/job-gauges-official-api | Public · Lua |
| 083 | Fork | tripo-python-sdk | Tripo-Developer/tripo-python-sdk | Public · Python |
| 084 | Fork | cinder | NorfolkNChance/cinder | Public · Python |
| 085 | Fork | colibri | JustVugg/colibri | Public · C |
| 086 | Fork | universal-modder | pick-of-gods/universal-modder | Public · Python |
| 087 | Fork | rsc-editor | iraqnroll/rsc-editor | Public · TypeScript |
| 088 | Fork | Reverse-Engineer-anything | NabilRFG12/Reverse-Engineer-anything | Public · TypeScript |
| 089 | Fork | BigData_Arxiv_Analysis | AureleoPKU/BigData_Arxiv_Analysis | Public · Python |
| 090 | Fork | zotero-docs | zotero/zotero-docs | Public · HTML |
| 091 | Fork | mwparserfromhell | earwig/mwparserfromhell | Public · Python |
| 092 | Fork | Kimi-K2 | MoonshotAI/Kimi-K2 | Public · Other |
| 093 | Fork | gibberlink | PennyroyalTea/gibberlink | Public · TypeScript |
| 094 | Fork | MUGEN | pick-of-gods/MUGEN | Public · Python |
| 095 | Fork | shap-e | openai/shap-e | Public · Python |
| 096 | Fork | runelite | NorfolkNChance/runelite | Public · Java |
| 097 | Fork | zotero-api-client | pick-of-gods/zotero-api-client | Public · JavaScript |
| 098 | Fork | skills-1 | anthropics/skills | Public · Python |
| 099 | Fork | OpenUSD | PixarAnimationStudios/OpenUSD | Public · C++ |
| 100 | Fork | godot | Alberto12345678999/godot | Public · C++ |
| 101 | Fork | fafbseg | natverse/fafbseg | Public · R |
| 102 | Fork | knowledge-work-plugins | anthropics/knowledge-work-plugins | Public · Python |
| 103 | Fork | image2cpp | javl/image2cpp | Public · JavaScript |
| 104 | Fork | mathlib4 | leanprover-community/mathlib4 | Public · Lean |
| 105 | Fork | trl | huggingface/trl | Public · Python |
| 106 | Fork | bevy | bevyengine/bevy | Public · Rust |
| 107 | Fork | DeCAL | AureleoPKU/DeCAL | Public · Python |
| 108 | Fork | ollama | ollama/ollama | Public · Go |
| 109 | Fork | FPCO-Dialog | lab-klc/FPCO-Dialog | Public |
| 110 | Fork | voicebox | pick-of-gods/voicebox | Public · JavaScript |
| 111 | Fork | 3D-Vision-Benchmark | UFPR-IPASP-PR/3D-Vision-Benchmark | Public · Python |
| 112 | Fork | github-changelog-generator | seando-adsk/github-changelog-generator | Public · Ruby |
| 113 | Fork | jacobian-lens | anthropics/jacobian-lens | Public · Python |
| 114 | Fork | ArtificialRosettaStone | pick-of-gods/ArtificialRosettaStone | Public · TeX |
| 115 | Fork | spectral-diffusion-playground | pick-of-gods/spectral-diffusion-playground | Public · Python |
| 116 | Fork | malecns | natverse/malecns | Public · R |
| 117 | Fork | Pix2Text | breezedeus/Pix2Text | Public · Jupyter Notebook |
| 118 | Fork | anime | juliangarnier/anime | Public · JavaScript |
| 119 | Fork | Pumpkin | vyPal/Pumpkin | Public · Rust |
| 120 | Fork | coconatfly | natverse/coconatfly | Public · R |
| 121 | Fork | react-base-table | Autodesk/react-base-table | Public · TypeScript |
| 122 | Fork | rag-copilot-app | tejus09/rag-copilot-app | Public · Python |
| 123 | Fork | Kimi-K2.5 | MoonshotAI/Kimi-K2.5 | Public · Other |
| 124 | Fork | kimi-code | MoonshotAI/kimi-code | Public · TypeScript |
| 125 | Fork | kosong | MoonshotAI/kosong | Public |
| 126 | Fork | kimi-cli | MoonshotAI/kimi-cli | Public · Python |
| 127 | Fork | EasyEdit | zjunlp/EasyEdit | Public · Jupyter Notebook |
| 128 | Fork | cavegemma | JuliusBrussee/cavegemma | Public · Python |
| 129 | Fork | Megatron-LM | NVIDIA/Megatron-LM | Public · Python |
| 130 | Fork | octobuild | NorfolkNChance/octobuild | Public · Rust |
| 131 | Fork | to-do-list-kv-template-123 | cloudflare/to-do-list-kv-template-123 | Public · JavaScript |
| 132 | Fork | templates | cloudflare/templates | Public · JavaScript |
| 133 | Fork | skills | vercel-labs/skills | Public · TypeScript |
| 134 | Fork | rs3-ai-bot-api | pick-of-gods/rs3-ai-bot-api | Public · TypeScript |
| 135 | Fork | my-chat-agent | pick-of-gods/my-chat-agent | Public · TypeScript |
| 136 | Fork | multiplayer-globe-template | pick-of-gods/multiplayer-globe-template | Public · TypeScript |
| 137 | Fork | llm-chat-app-template | pick-of-gods/llm-chat-app-template | Public · JavaScript |
| 138 | Fork | hermes-agent | NousResearch/hermes-agent | Public · Python |
| 139 | Fork | ai-sec-resources | Arcanum-Sec/ai-sec-resources | Public · HTML |
| 140 | Fork | ai-chat | pick-of-gods/ai-chat | Public · TypeScript |
| 141 | Fork | open-design | nexu-io/open-design | Public · TypeScript |
| 142 | Fork | kingwenfinance | pick-of-gods/kingwenfinance | Public · Python |
| 143 | Fork | archive-org-api-knowledge-base | LARIkoz/archive-org-api-knowledge-base | Public |
| 144 | Fork | Core-Framework | Open-RSC/Core-Framework | Public · Java |
| 145 | Fork | lore-desktop | NorfolkNChance/lore-desktop | Public · Rust |
| 146 | Fork | experimental-projects | trizen/experimental-projects | Public · Perl |
| 147 | Fork | ai-video-avatar | VinceBmmrt/ai-video-avatar | Public · TypeScript |
| 148 | Fork | video | ed-donner/video | Public · TypeScript |
| 149 | Fork | ScopeEdit | lab-klc/ScopeEdit | Public · Python |
| 150 | Fork | world-of-claudecraft | NorfolkNChance/world-of-claudecraft | Public · TypeScript |
| 151 | Fork | TES5Edit | TES5Edit/TES5Edit | Public · Pascal |
| 152 | Fork | vla-lab | lz-googlefycy/vla-lab | Public · Python |
| 153 | Fork | CheXmix | StanfordMIMI/CheXmix | Public · Python |
| 154 | Fork | neuprintr | natverse/neuprintr | Public · R |
| 155 | Fork | cuda-gdb | NVIDIA/cuda-gdb | Public · C |
| 156 | Fork | NemoClaw | mainroach/NemoClaw | Public · TypeScript |
| 157 | Fork | evals | openai/evals | Public · Python |
| 158 | Fork | personal-website | NorfolkNChance/personal-website | Public · Python |
| 159 | Fork | openai-realtime-solar-system | openai/openai-realtime-solar-system | Public · TypeScript |
| 160 | Fork | GeoMotionGPT | pick-of-gods/GeoMotionGPT | Public · Python |
| 161 | Fork | OpenClaw-Kimi2.5-FreeAPI | Ryuki0x1/OpenClaw-Kimi2.5-FreeAPI | Public · Shell |
| 162 | Fork | K2-Vendor-Verifier | MoonshotAI/K2-Vendor-Verifier | Public · Python |
| 163 | Fork | oeis-tui | hako/oeis-tui | Public · Rust |
| 164 | Fork | tensorflow-riemopt | master/tensorflow-riemopt | Public · Python |
| 165 | Fork | viral-twin | pick-of-gods/viral-twin | Public |
| 166 | Fork | Miles | cheneyYoon/Miles | Public · Python |
| 167 | Fork | collisionvis | splash-damage/collisionvis | Public · C++ |
| 168 | Fork | mesop-app | NorfolkNChance/mesop-app | Public · Python |
| 169 | Fork | SimTeach | chrisma71/SimTeach | Public · TypeScript |
| 170 | Fork | Red9_StudioPack_Python3 | markj3d/Red9_StudioPack_Python3 | Public · Python |
| 171 | Fork | NorfolkNChance.github.io | NorfolkNChance/NorfolkNChance.github.io | Public · HTML |
| 172 | Fork | Upgraded-Depth-Anything-V2 | MackinationsAi/Upgraded-Depth-Anything-V2 | Public · Python |
| 173 | Fork | spinningup | openai/spinningup | Public · Python |
| 174 | Fork | point-e | openai/point-e | Public · Python |
| 175 | Fork | glide-text2im | openai/glide-text2im | Public · Python |
| 176 | Fork | Red9_StudioPack | markj3d/Red9_StudioPack | Public · Python |
| 177 | Fork | diffusion | hojonathanho/diffusion | Public · Python |
| 178 | Fork | runelite-open-osrs | open-osrs/runelite | Public · Java |
| 179 | Fork | Automatic-Number-Plate-Recognition-Using-YOLOv7-EasyOCR | ANPR-ORG/Automatic-Number-Plate-Recognition-Using-YOLOv7-EasyOCR | Public · Jupyter Notebook |
| 180 | Fork | plugins | open-osrs/plugins | Public · Java |
| 181 | Fork | gta-re3 | hackpascal/gta-re3 | Public · C++ |
| 182 | Fork | fairseq-1 | RayeRen/fairseq-1 | Public · Python |
| 183 | Fork | GrNet | zhiwu-huang/GrNet | Public · MATLAB |
| 184 | Fork | tradigitools | markj3d/tradigitools | Public · C++ |
| 185 | Fork | wavenet_vocoder | RayeRen/wavenet_vocoder | Public · Python |
| 186 | Fork | translators | fcheslack/translators | Public · JavaScript |
| 187 | Fork | tensor2tensor | RayeRen/tensor2tensor | Public · Python |
| 188 | Fork | training-exercise | pick-of-gods/training-exercise | Public · JavaScript |

---

## 6. Known gaps

- Hunk-level reconstruction of the merge resolution was not performed; only the parent/child diffs and the presence/absence of the self-audit section were checked.
- Remote branches and commits were not fetched; this reflects local history only.
- Execution of `fix_conflicts.py` is not recorded anywhere in the commit metadata.

---

## 7. Recommended next steps

1. **Done** — `README.reconstructed-candidate.md` (2026-12-23) restores the November 18 section verbatim from `16c0d61:README.md` lines 363–382, corrects the footer to 57/131 and the snapshot Total to 188, and preserves the original 62/126 and `OF 62 REPOSITORIES` in its banner. `README.md` and the post-merge `2f03f2b` README are untouched.
2. **Done in the candidate only** — the summary correction is applied there; the working `README.md` still carries 62/126, pending a decision to promote the candidate.
3. **Open** — a hunk-level preservation matrix (each README generation against its parents) has not been produced.

## 8. Candidate artifact and the three states (2026-12-23)

| Artifact | Meaning | Self-audit | Footer counts |
| --- | --- | --- | --- |
| `16c0d61:README.md` | Nov 18 pre-merge source | present (line 363) | 57/131 |
| `2f03f2b:README.md` | Actual historical merge result | absent | 57/131 |
| `README.reconstructed-candidate.md` | Base `1e57e5d` + recovered section + corrected counts | present (restored verbatim) | 57/131, Total 188 |
| `README.md` (working tree) | Current presentation; uncommitted dropdown menus only | absent | 62/126, Total 62 |

Mechanism status: `fix_conflicts.py` implements a HEAD-side policy; whether it ran is **NOT VERIFIED**. The candidate asserts no cause.

The 62/126 value was introduced after the merge by `f87a708` (2026-11-19 13:11), not by `2f03f2b`. `16c0d61` and `2f03f2b` both carry 57/131.

---

## 9. Fork contribution scan (2026-12-23)

Artifact: `FORK_CONTRIBUTIONS.md` — 131 `[F]` repositories scanned by anonymous blobless clone, author-matched, and measured.

| Result | Count |
| --- | ---: |
| Forks scanned | 131 |
| With ≥1 Kbro-authored commit | 45 |
| — content commits (stats measured) | 32 |
| — merge-only | 13 |
| No Kbro-authored commit | 86 |

Method: `git clone --bare --filter=blob:none`, `git log --all`, author regex `kbro1989|kbro|kristain33rs|pick of gods` (case-insensitive), `git show --numstat` per non-merge commit. Merges counted separately and excluded from line/file totals. Attribution is author name/email only; committer and co-authorship are not checked.

Raw records: `AppData/Local/hermes/cache/scratch/forkscan/contributions.jsonl`; scanner: `.../forkscan/scan_fork_contributions.py` (resumable).

Attribution validation (2026-12-23): independent re-clone/re-count of all 45 matches — 45/45 commit, merge, and content counts reproduce. Three author emails observed (`149967879+Kbro1989@users.noreply.github.com`, `kristain33rs@gmail.com`, `kbro1989@users.noreply.github.com`); 106 commits have a committer email different from the author (rebase/cherry-pick/web/import). Largest changesets include libZotero 1,275,116 lines, voicebox 796,690, quantum-simulation 600,471, Megatron-LM 543,133, cinder 253,341. Validation records: `.../forkscan/attribution_validation.jsonl`.

Known limits: anonymous clone only (private repos unmeasurable — none here); branches present in the clone only; merge commits carry no content stats; type labels are derived from subjects.


---

## 10. Account-level snapshot (2026-12-23)

**REPORTED** (user-supplied GitHub account view; not queried from the API in this session).

| Metric | Previous portfolio snapshot | Current profile |
| --- | ---: | ---: |
| Public repositories | 188 (Nov 18 README) | 209 |
| Difference | — | +21 |
| Stars | not recorded | 6 |

Distinctions preserved:

- 209 is an account-level repository count, not 209 original projects; it may include forks.
- The 188-entry inventory remains a dated historical snapshot and is not overwritten.
- Ownership classification (source vs fork) for the 21 additional repositories is not established.
- `FORK_CONTRIBUTIONS.md` covers the 131 forks inside the 188 inventory only. Any of the 21 that are forks would need their own scan before joining that index.

Open inputs needed to extend this: the identity of the 21 repositories, or an account-level export with visibility and fork flags.

*Generated 2026-12-23 from local git objects and the working tree. No network access was used.*
