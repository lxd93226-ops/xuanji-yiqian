source visual truth path: /Users/dong/Documents/Codex/tmp/xuanxue-source-option-2.png
implementation screenshot path: /Users/dong/Documents/Codex/tmp/xuanxue-paper-home-implementation.png
viewport: 390 x 844
state: home screen, logged-out/local empty-history state
full-view comparison evidence: /Users/dong/Documents/Codex/tmp/xuanxue-paper-comparison.png
focused region comparison evidence: not needed; the full-view comparison clearly shows brand/header, hero, feature grid, recent-record area, and bottom navigation. Additional live checks covered form, result, and poster modal states.

**Findings**
- No P0/P1/P2 findings remain.
- [P3] Recent-record content differs from the source mock.
  Location: home / recent records.
  Evidence: source option shows three mock history rows with watercolor thumbnails; implementation correctly shows an empty-state message because the local browser has no saved records.
  Impact: acceptable product-state difference, not a design implementation defect.
  Fix: once real records exist, record rows already render in the redesigned row style; optional future polish could add light thumbnail art per record type.

**Required Fidelity Surfaces**
- Fonts and typography: passed. Serif display headings, readable sans body, and small-label hierarchy match the paper-almanac direction. No old emoji headings remain in the checked home state.
- Spacing and layout rhythm: passed. The implementation keeps the same mobile rhythm: brand header, hero, feature grid, recommendation rows, recent records, and bottom nav. It is slightly more compact than the ImageGen mock to fit the real app's existing sections.
- Colors and visual tokens: passed. Ivory paper base, charcoal ink, muted jade primary action, antique gold nav accent, and cinnabar section marks match the selected direction.
- Image quality and asset fidelity: passed. A generated watercolor fortune-stick hero asset is embedded directly in the single HTML file and matches the source art direction.
- Copy and content: passed. Existing product labels and all core functions are preserved; homepage copy now follows the selected paper-almanac tone.

**Patches Made Since Previous QA Pass**
- Replaced dark/ink theme with light rice-paper design system.
- Added generated watercolor hero asset and Material Symbols icon system.
- Redesigned home hero, feature grid, recommendation rows, cards, forms, result surfaces, tab bar, toast, and modal styling.
- Removed remaining emoji-style UI headings.
- Changed poster modal default template from dark xuanxue to light gufeng/paper style.

**Implementation Checklist**
- Keep current HTML as the source of truth.
- Use the local preview URL to review the redesigned app.
- Test a saved record state if real history exists in the browser.

**Follow-up Polish**
- Add per-record watercolor thumbnails if the history section should match the source mock exactly when records exist.
- Consider a lighter generated poster template later so shared output fully matches the new app shell.

final result: passed
