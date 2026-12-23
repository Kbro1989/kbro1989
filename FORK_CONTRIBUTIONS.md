# Fork Contributions — Kbro1989

**Scope.** All 131 `[F]` repositories in the `README.md` inventory (058–188).

**Scope note (2026-12-23):** the GitHub account now reports 209 public repositories (+21 vs the 188-entry inventory). This artifact covers only the 131 forks inside that 188-entry inventory; the 21 additional repositories are out of scope until identified and classified.
**Generated.** 2026-12-23, from local git clones of `Kbro1989/<repo>`.
**Artifact status.** Generated; regenerable from git history. Attribution counts re-verified 2026-12-23. No committed data.

---

## Method

1. Parse the 131 `[F]` entries from the `README.md` footer (number, local name, upstream).
2. Clone each fork anonymously with `git clone --bare --filter=blob:none` (commit/tree objects only; blobs fetched on demand for diffs).
3. List all commits with `git log --all` and keep those whose author name or email matches `kbro1989`, `kbro`, `kristain33rs`, or `pick of gods` (case-insensitive).
4. For each non-merge match, read `git show --numstat` and sum additions, deletions, and files.
5. Merge commits are counted separately and excluded from addition/deletion/file totals.
6. Classify intensity and contribution type from the measured counts and commit subjects.

**Attribution.** Author name/email only. Committer identity is not checked, and co-authored commits are not attributed. A matching display name or email is the evidence; no display-name-only guesses are used.

**Measurement rules.**

- Counts are commits authored by Kbro1989 across all branches (`--all`), deduplicated by SHA.
- `+additions / −deletions` is cumulative commit activity for those commits, **not** net repository growth and not a diff against upstream.
- Merge commits are recorded separately and never double-counted into file/line totals.
- Inherited upstream commits are not counted; only commits whose author metadata matches.
- `UNKNOWN` / `PARTIAL` would be used where attribution or stats could not be established; none occurred in this run.

## Result

| Measure | Count |
| --- | ---: |
| Forks scanned | 131 |
| Forks with ≥1 Kbro-authored commit | 45 |
| — with content commits (stats measured) | 32 |
| — merge-only (no content commits) | 13 |
| Forks with no Kbro-authored commit | 86 |

### Content contributions (32)

| # | Repository | Upstream | Commits | Merges | Content | Additions / deletions | Files | First → last | Intensity | Type (derived) | Evidence |
| :--: | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 060 | unsuper_tts_asr | RayeRen/unsuper_tts_asr | 1 | 0 | 1 | +68 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | bf05fc32 |
| 061 | multilingual-kd-pytorch | RayeRen/multilingual-kd-pytorch | 1 | 0 | 1 | +162 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 3eacf3a2 |
| 062 | fastspeech-poster | RayeRen/fastspeech-poster | 1 | 0 | 1 | +7 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 6b4dd8c7 |
| 063 | data-mining-python | RayeRen/data-mining-python | 1 | 0 | 1 | +214 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 2b20a7ad |
| 065 | OpenJarvis | open-jarvis/OpenJarvis | 28 | 2 | 26 | +65,261 / −2,453 | 342 | 2026-07-04 → 2026-11-27 | SUBSTANTIAL | bug fix | f369d494, 8e93be2e |
| 068 | rsmv | skillbert/rsmv | 10 | 1 | 9 | +85,480 / −5,773 | 444 | 2026-08-28 → 2026-12-15 | TARGETED | bug fix | db25199d, 566c4ed3 |
| 070 | quantum-simulation | rasidi3112/quantum-simulation | 32 | 5 | 27 | +920,615 / −709 | 779 | 2026-08-02 → 2026-12-08 | SUBSTANTIAL | bug fix | f6223a3b, 306a2831 |
| 075 | alt1 | skillbert/alt1 | 1 | 0 | 1 | +226 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | d6b786bd |
| 076 | libZotero | fcheslack/libZotero | 9 | 0 | 9 | +2,420,065 / −68,141 | 3507 | 2026-08-09 → 2026-10-27 | TARGETED | refactoring | de1233fc, 5dfa22d4 |
| 084 | cinder | NorfolkNChance/cinder | 5 | 0 | 5 | +284,785 / −86 | 280 | 2026-07-27 → 2026-10-13 | TARGETED | feature/integration | bdb3d97f, 8b2a1a35 |
| 089 | BigData_Arxiv_Analysis | AureleoPKU/BigData_Arxiv_Analysis | 5 | 0 | 5 | +8,882 / −2,359 | 50 | 2026-09-13 → 2026-10-04 | TARGETED | feature/integration | 8d40b4c7, 2e749123 |
| 090 | zotero-docs | zotero/zotero-docs | 1 | 0 | 1 | +1,107 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 5dc33128 |
| 091 | mwparserfromhell | earwig/mwparserfromhell | 3 | 1 | 2 | +127 / −0 | 2 | 2026-07-06 → 2026-10-04 | TRACE | documentation | dc1244ac, a8b8e8bd |
| 092 | Kimi-K2 | MoonshotAI/Kimi-K2 | 1 | 0 | 1 | +13 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | dd902d5d |
| 093 | gibberlink | PennyroyalTea/gibberlink | 1 | 0 | 1 | +45 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 54394f6f |
| 094 | MUGEN | pick-of-gods/MUGEN | 1 | 0 | 1 | +137 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | bb212141 |
| 095 | shap-e | openai/shap-e | 1 | 0 | 1 | +230 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 007c202b |
| 098 | skills-1 | anthropics/skills | 2 | 1 | 1 | +8 / −90 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | 623601e0, c358a2e0 |
| 110 | voicebox | pick-of-gods/voicebox | 4 | 2 | 2 | +808,600 / −20 | 1834 | 2026-07-20 → 2026-11-25 | TRACE | refactoring | db42c0e6, 7f4097cf |
| 123 | Kimi-K2.5 | MoonshotAI/Kimi-K2.5 | 1 | 0 | 1 | +11 / −0 | 1 | 2026-10-04 → 2026-10-04 | TRACE | feature/integration | 9f950ed2 |
| 129 | Megatron-LM | NVIDIA/Megatron-LM | 3 | 0 | 3 | +543,107 / −195 | 55 | 2026-07-06 → 2026-07-07 | TARGETED | bug fix | 19f1a30c, 5cbf6271 |
| 131 | to-do-list-kv-template-123 | cloudflare/to-do-list-kv-template-123 | 3 | 0 | 3 | +61,635 / −107 | 36 | 2026-04-20 → 2026-07-06 | TARGETED | documentation | 3e9efb77, 4e2e58ab |
| 132 | templates | cloudflare/templates | 1 | 0 | 1 | +5 / −112 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | cc703ac9 |
| 133 | skills | vercel-labs/skills | 1 | 0 | 1 | +4 / −532 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | 33a8cf5c |
| 134 | rs3-ai-bot-api | pick-of-gods/rs3-ai-bot-api | 4 | 0 | 4 | +382 / −118 | 4 | 2025-10-16 → 2026-07-06 | TARGETED | documentation | 557717da, 8e8a61a6 |
| 135 | my-chat-agent | pick-of-gods/my-chat-agent | 7 | 0 | 7 | +207 / −349 | 7 | 2025-10-22 → 2026-07-06 | TARGETED | documentation | 6d321780, fd690134 |
| 136 | multiplayer-globe-template | pick-of-gods/multiplayer-globe-template | 28 | 2 | 26 | +61,033 / −771 | 118 | 2026-03-23 → 2026-07-06 | SUBSTANTIAL | bug fix | db70e161, abdca211 |
| 137 | llm-chat-app-template | pick-of-gods/llm-chat-app-template | 27 | 0 | 27 | +1,620 / −1,726 | 27 | 2025-10-07 → 2026-07-06 | SUBSTANTIAL | documentation | 096839f6, e678761f |
| 138 | hermes-agent | NousResearch/hermes-agent | 1 | 0 | 1 | +4 / −257 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | 811d6b33 |
| 139 | ai-sec-resources | Arcanum-Sec/ai-sec-resources | 1 | 0 | 1 | +4 / −134 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | 18bf322d |
| 140 | ai-chat | pick-of-gods/ai-chat | 36 | 0 | 36 | +753 / −12,129 | 35 | 2025-10-08 → 2026-07-06 | SUBSTANTIAL | documentation | d6e286bc, f0c4230b |
| 141 | open-design | nexu-io/open-design | 1 | 0 | 1 | +12 / −737 | 1 | 2026-07-06 → 2026-07-06 | TRACE | documentation | 91de94c7 |

### Merge-only attribution (13)

These forks have Kbro-authored commits, but every match is a merge commit; no content commit was measured.

| # | Repository | Upstream | Commits | Merges | Content | Additions / deletions | Files | First → last | Intensity | Type (derived) | Evidence |
| :--: | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 059 | graphify | Graphify-Labs/graphify | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | e451e2da |
| 069 | maya-usd | Autodesk/maya-usd | 2 | 2 | 0 | +0 / −0 | 0 | — → — | — | merge-only | ae3a7291 |
| 077 | Token-Print | Sudharsanselvaraj/Token-Print | 3 | 3 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 946e73d5 |
| 078 | cookbook | google-gemini/cookbook | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 1efe0807 |
| 085 | colibri | JustVugg/colibri | 4 | 4 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 2fd8bf2d |
| 086 | universal-modder | pick-of-gods/universal-modder | 2 | 2 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 0662b3e8 |
| 087 | rsc-editor | iraqnroll/rsc-editor | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | e6ff70ee |
| 096 | runelite | NorfolkNChance/runelite | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 1e6d6261 |
| 099 | OpenUSD | PixarAnimationStudios/OpenUSD | 3 | 3 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 63d66c17 |
| 100 | godot | Alberto12345678999/godot | 4 | 4 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 05f6bd93 |
| 105 | trl | huggingface/trl | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 07cf825d |
| 106 | bevy | bevyengine/bevy | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | b81f754b |
| 112 | github-changelog-generator | seando-adsk/github-changelog-generator | 1 | 1 | 0 | +0 / −0 | 0 | — → — | — | merge-only | 59c011b9 |

### Forks with no Kbro-authored commit (86)

| # | Repository | Upstream | Result |
| :--: | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 058 | trureturing | the-omega-institute/trureturing | no Kbro-authored commit |
| 064 | ml-for-3d-course | huggingface/ml-for-3d-course | no Kbro-authored commit |
| 066 | pygraphviz | pygraphviz/pygraphviz | no Kbro-authored commit |
| 067 | rs3-Watchdog | GrynjolfLabs/rs3-Watchdog | no Kbro-authored commit |
| 071 | hyperframes | heygen-com/hyperframes | no Kbro-authored commit |
| 072 | remotion | remotion-dev/remotion | no Kbro-authored commit |
| 073 | react-spring | pmndrs/react-spring | no Kbro-authored commit |
| 074 | pixijs | pixijs/pixijs | no Kbro-authored commit |
| 079 | runelite-watchdog | adamk33n3r/runelite-watchdog | no Kbro-authored commit |
| 080 | prompt2rig | blendi-remade/prompt2rig | no Kbro-authored commit |
| 081 | entity-hider | Rcm37/entity-hider | no Kbro-authored commit |
| 082 | job-gauges-official-api | NadyaNayme/job-gauges-official-api | no Kbro-authored commit |
| 083 | tripo-python-sdk | Tripo-Developer/tripo-python-sdk | no Kbro-authored commit |
| 088 | Reverse-Engineer-anything | NabilRFG12/Reverse-Engineer-anything | no Kbro-authored commit |
| 097 | zotero-api-client | pick-of-gods/zotero-api-client | no Kbro-authored commit |
| 101 | fafbseg | natverse/fafbseg | no Kbro-authored commit |
| 102 | knowledge-work-plugins | anthropics/knowledge-work-plugins | no Kbro-authored commit |
| 103 | image2cpp | javl/image2cpp | no Kbro-authored commit |
| 104 | mathlib4 | leanprover-community/mathlib4 | no Kbro-authored commit |
| 107 | DeCAL | AureleoPKU/DeCAL | no Kbro-authored commit |
| 108 | ollama | ollama/ollama | no Kbro-authored commit |
| 109 | FPCO-Dialog | lab-klc/FPCO-Dialog | no Kbro-authored commit |
| 111 | 3D-Vision-Benchmark | UFPR-IPASP-PR/3D-Vision-Benchmark | no Kbro-authored commit |
| 113 | jacobian-lens | anthropics/jacobian-lens | no Kbro-authored commit |
| 114 | ArtificialRosettaStone | pick-of-gods/ArtificialRosettaStone | no Kbro-authored commit |
| 115 | spectral-diffusion-playground | pick-of-gods/spectral-diffusion-playground | no Kbro-authored commit |
| 116 | malecns | natverse/malecns | no Kbro-authored commit |
| 117 | Pix2Text | breezedeus/Pix2Text | no Kbro-authored commit |
| 118 | anime | juliangarnier/anime | no Kbro-authored commit |
| 119 | Pumpkin | vyPal/Pumpkin | no Kbro-authored commit |
| 120 | coconatfly | natverse/coconatfly | no Kbro-authored commit |
| 121 | react-base-table | Autodesk/react-base-table | no Kbro-authored commit |
| 122 | rag-copilot-app | tejus09/rag-copilot-app | no Kbro-authored commit |
| 124 | kimi-code | MoonshotAI/kimi-code | no Kbro-authored commit |
| 125 | kosong | MoonshotAI/kosong | no Kbro-authored commit |
| 126 | kimi-cli | MoonshotAI/kimi-cli | no Kbro-authored commit |
| 127 | EasyEdit | zjunlp/EasyEdit | no Kbro-authored commit |
| 128 | cavegemma | JuliusBrussee/cavegemma | no Kbro-authored commit |
| 130 | octobuild | NorfolkNChance/octobuild | no Kbro-authored commit |
| 142 | kingwenfinance | pick-of-gods/kingwenfinance | no Kbro-authored commit |
| 143 | archive-org-api-knowledge-base | LARIkoz/archive-org-api-knowledge-base | no Kbro-authored commit |
| 144 | Core-Framework | Open-RSC/Core-Framework | no Kbro-authored commit |
| 145 | lore-desktop | NorfolkNChance/lore-desktop | no Kbro-authored commit |
| 146 | experimental-projects | trizen/experimental-projects | no Kbro-authored commit |
| 147 | ai-video-avatar | VinceBmmrt/ai-video-avatar | no Kbro-authored commit |
| 148 | video | ed-donner/video | no Kbro-authored commit |
| 149 | ScopeEdit | lab-klc/ScopeEdit | no Kbro-authored commit |
| 150 | world-of-claudecraft | NorfolkNChance/world-of-claudecraft | no Kbro-authored commit |
| 151 | TES5Edit | TES5Edit/TES5Edit | no Kbro-authored commit |
| 152 | vla-lab | lz-googlefycy/vla-lab | no Kbro-authored commit |
| 153 | CheXmix | StanfordMIMI/CheXmix | no Kbro-authored commit |
| 154 | neuprintr | natverse/neuprintr | no Kbro-authored commit |
| 155 | cuda-gdb | NVIDIA/cuda-gdb | no Kbro-authored commit |
| 156 | NemoClaw | mainroach/NemoClaw | no Kbro-authored commit |
| 157 | evals | openai/evals | no Kbro-authored commit |
| 158 | personal-website | NorfolkNChance/personal-website | no Kbro-authored commit |
| 159 | openai-realtime-solar-system | openai/openai-realtime-solar-system | no Kbro-authored commit |
| 160 | GeoMotionGPT | pick-of-gods/GeoMotionGPT | no Kbro-authored commit |
| 161 | OpenClaw-Kimi2.5-FreeAPI | Ryuki0x1/OpenClaw-Kimi2.5-FreeAPI | no Kbro-authored commit |
| 162 | K2-Vendor-Verifier | MoonshotAI/K2-Vendor-Verifier | no Kbro-authored commit |
| 163 | oeis-tui | hako/oeis-tui | no Kbro-authored commit |
| 164 | tensorflow-riemopt | master/tensorflow-riemopt | no Kbro-authored commit |
| 165 | viral-twin | pick-of-gods/viral-twin | no Kbro-authored commit |
| 166 | Miles | cheneyYoon/Miles | no Kbro-authored commit |
| 167 | collisionvis | splash-damage/collisionvis | no Kbro-authored commit |
| 168 | mesop-app | NorfolkNChance/mesop-app | no Kbro-authored commit |
| 169 | SimTeach | chrisma71/SimTeach | no Kbro-authored commit |
| 170 | Red9_StudioPack_Python3 | markj3d/Red9_StudioPack_Python3 | no Kbro-authored commit |
| 171 | NorfolkNChance.github.io | NorfolkNChance/NorfolkNChance.github.io | no Kbro-authored commit |
| 172 | Upgraded-Depth-Anything-V2 | MackinationsAi/Upgraded-Depth-Anything-V2 | no Kbro-authored commit |
| 173 | spinningup | openai/spinningup | no Kbro-authored commit |
| 174 | point-e | openai/point-e | no Kbro-authored commit |
| 175 | glide-text2im | openai/glide-text2im | no Kbro-authored commit |
| 176 | Red9_StudioPack | markj3d/Red9_StudioPack | no Kbro-authored commit |
| 177 | diffusion | hojonathanho/diffusion | no Kbro-authored commit |
| 178 | runelite-open-osrs | open-osrs/runelite | no Kbro-authored commit |
| 179 | Automatic-Number-Plate-Recognition-Using-YOLOv7-EasyOCR | ANPR-ORG/Automatic-Number-Plate-Recognition-Using-YOLOv7-EasyOCR | no Kbro-authored commit |
| 180 | plugins | open-osrs/plugins | no Kbro-authored commit |
| 181 | gta-re3 | hackpascal/gta-re3 | no Kbro-authored commit |
| 182 | fairseq-1 | RayeRen/fairseq-1 | no Kbro-authored commit |
| 183 | GrNet | zhiwu-huang/GrNet | no Kbro-authored commit |
| 184 | tradigitools | markj3d/tradigitools | no Kbro-authored commit |
| 185 | wavenet_vocoder | RayeRen/wavenet_vocoder | no Kbro-authored commit |
| 186 | translators | fcheslack/translators | no Kbro-authored commit |
| 187 | tensor2tensor | RayeRen/tensor2tensor | no Kbro-authored commit |
| 188 | training-exercise | pick-of-gods/training-exercise | no Kbro-authored commit |


---

## Attribution validation (2026-12-23)

Independent re-clone and re-count of all 45 matches: **45/45 commit, merge, and content counts reproduce exactly.**

**Author identities observed** (distinct emails across matched commits):

- `149967879+Kbro1989@users.noreply.github.com`
- `kristain33rs@gmail.com`
- `kbro1989@users.noreply.github.com`

**Committer divergence:** 106 matched commits have a committer email different from the author email — consistent with rebasing, cherry-picking, web commits, or imports. Attribution remains author-based; committer identity is not evidence of authorship.

**Unusually large changesets** (top 10 by lines):

| Repository | Commit | + | − | Files | Subject |
| --- | --- | ---: | ---: | ---: | --- |
| libZotero | `4d1c5398` | 1,207,311 | 67,805 | 612 | updated |
| libZotero | `18b2c370` | 963,733 | 270 | 2253 | Refactor code structure for improved readability and maintainability |
| voicebox | `5a432683` | 796,690 | 0 | 1824 | . |
| quantum-simulation | `42e93b36` | 600,471 | 0 | 228 | Day 7: CPD audit reports, evidence register, and validation artifacts |
| Megatron-LM | `5cbf6271` | 543,099 | 34 | 51 | feat: add kingwen_train_data/kingwen dataset runtime, transformers-src, and toke |
| cinder | `90c0684e` | 253,341 | 0 | 139 | feat: add King Wen transition validator and colony adapter |
| libZotero | `e23fa7dc` | 178,265 | 1 | 568 | Flatten upstream/ submodule into regular tracked files; remove gitlink to fchesl |
| quantum-simulation | `348a059d` | 104,485 | 0 | 164 | Day 8: Additional audit artifacts, environment contracts, and validation reports |
| quantum-simulation | `56570fa6` | 101,144 | 0 | 33 | Day 6: 3D GPU asset suite and numerical artifacts |
| cinder | `bdb3d97f` | 27,980 | 12 | 83 | , |

These are real commits in the clone history. Several are bulk imports, flattens, generated-data commits, or audit artifacts rather than feature work; they are listed so the totals can be read with that in mind.

**Audit qualifications:**

1. **Attribution** — matching author metadata is evidence of attribution, not cryptographic proof of personal authorship. Classification stays author-matched until identities are independently corroborated.
2. **Cumulative statistics** — summed per-commit additions and deletions are historical activity, not net surviving changes. A line added and later removed appears in both totals.
3. **History coverage** — results describe branches and commits present in the clones, not necessarily every contribution ever made on GitHub.

**Note:** quantum-simulation is recorded with 32 commits / 5 merges / 27 content / +920,615 −709 / 779 files.


---

## Intensity classes

| Class | Rule |
| --- | --- |
| `TRACE` | 1–2 content commits |
| `TARGETED` | 3–9 content commits, or < 200 changed lines |
| `SUBSTANTIAL` | 10–49 content commits, or < 2,000 changed lines |
| `EXTENSIVE` | 50+ content commits, or 2,000+ changed lines |

## Contribution types

Derived from commit subjects: bug fix, documentation, refactoring, feature/integration, performance, other. This is a heuristic summary, not a claim about every commit.

## Limitations

- Anonymous HTTPS clone; private repositories would not be measurable (none of the 131 were private).
- Blobless clone means stats are computed from lazily fetched blobs; a commit whose diff could not be read would be `PARTIAL` (none occurred).
- Only the default and other refs present in the clone are covered; branches not fetched by the clone are not.
- Author attribution is metadata-based; rebased or rewritten commits may carry different identities.

## Regeneration

Scanner: `C:/Users/krist/AppData/Local/hermes/cache/scratch/forkscan/scan_fork_contributions.py`
Raw records: `C:/Users/krist/AppData/Local/hermes/cache/scratch/forkscan/contributions.jsonl`

Re-run after repository changes; the scanner is resumable and skips indexed repositories already present in the JSONL.
