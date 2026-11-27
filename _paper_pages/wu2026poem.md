---
paper_key: wu2026poem
hero_author_note: Haoyi Wu and Yunkai Dang contributed equally.
show_auto_preview: true
---

## Overview

POEM speeds up long-context prefilling by estimating how much each key–value block would change the attention output if removed. It shortlists blocks by attention mass, reranks them by estimated output error, and selects how many to keep using a threshold calibrated for each attention head.
