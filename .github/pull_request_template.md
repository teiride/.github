<!-- Title: Conventional Commit, it becomes the squash commit.  e.g.  feat(stories): record video stories -->

Closes #

## What changed
<!-- What the rider sees, then what moved in the code. Both platforms unless stated. -->

## Screenshots
<!-- iOS and Android, light and dark, for every screen this touches. Drag the images in. -->

| | iOS light | iOS dark | Android light | Android dark |
|---|---|---|---|---|
| Screen | | | | |

## Checks run
<!-- Paste the summary from tools/gate.sh. GitHub Actions is off, so this is the record. -->

## Checklist
- [ ] iOS and Android match in design and flow
- [ ] Light and dark; theme tokens only, no hard-coded colours or sizes
- [ ] New strings in en, ne and hi (through the generator in tools/ where the section has one)
- [ ] No dead taps, "coming soon" or placeholder screens; empty, loading and error states done
- [ ] Brand rules: "Teiride", no maker names, logos or colours (D-024); no guessed vehicle commands
- [ ] No personal data sent to outside services; User-Agent `Teiride/1.0`
- [ ] Docs updated where the behaviour changed (`docs/08-progress/feature-gaps.md`, the module brief)
