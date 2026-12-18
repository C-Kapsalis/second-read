# Second Read 0.3.4 — admonitions in context, code blocks, links

The documentation pathway gains rules that came out of review comments on
documentation changes.

Admonitions are now judged with what stands around them: two boxes in a row about
the same thing become one, a box that tells the reader to do something becomes a
step, the same kind of statement gets the same level on every page, and `caution`
is told apart from `warning` by what it costs to recover. When nobody knows what
happens to a reader who ignores a box, the level waits for an answer. The scale
covers tutorials, how-to guides, reference and explanation pages, and leaves
release notes to the project's own habit.

New sections cover code blocks (commands and output in separate blocks, output
as plain text with no copy button, long commands broken so that all of them
show) and links (link text that names the page it opens, the upstream project
before a vendor, redirects, and outside issues given as the reason for a step).
Headings carry no inline code.

In the per-artifact checks: a how-to guide is no longer marked down for lacking
a final check, only for a check that comes too early, shows no success state or
is missing mid-procedure. Placeholders in how-to guides and reference pages are
left alone. A reference page made of many same-shaped sections becomes a table.
A glossary holds the product's terms and the ones its readers may not know, and
a term is linked at first use on a page. A tutorial that installs on the reader's
own machine says so, and its tear-down leaves what was there before.

Six paired decisions were added. Editing behavior, the offline editor and the
scripts are unchanged.

# Second Read 0.3.3 — admonitions

The documentation pathway gains a scale for choosing admonitions, by what happens
to a reader who ignores one: `note`, `important`, `caution`, `warning`, `danger`
and `error`. `tip` and `hint` are never used. An admonition goes before the step
it governs. The project's own documentation style guide still wins where it
defines admonitions differently. Two paired decisions show an admonition that is
too weak and one that is too strong. Editing behavior, the offline editor and the
scripts are unchanged.

# Second Read 0.3.2 — documentation pathway

The documentation pathway no longer names an outside style guide. It applies the
project's own documentation style guide when one exists and built-in defaults
otherwise (US English, sentence-case headings, descriptive link labels, clear
lists, copyable code blocks, abbreviations spelled out on first use).

A new `references/DOCUMENTATION-ARTIFACTS.md` loads when an edit depends on an
artifact's structure. It covers the four Diátaxis types, documentation home
pages, glossaries, contributing guides and pull request templates, and release
notes. `ESSAYS-AND-EXPLANATIONS.md` gains a section on technical blog posts.
Editing behavior, the offline editor and the scripts are unchanged.

# Second Read 0.3.1 — portable plugin package

Adds a skills-only portable plugin package with listing metadata and icon for
ChatGPT/Codex directory review. Adds packaging and publishing instructions for
the standalone skill, Claude plugin and portable package. Existing editing
behavior is unchanged.

# Second Read 0.3.0 — editorial architecture and context update

One skill, same optional offline editor, no forced output or UI change.

Changes: leaner `SKILL.md`; unified semantic/reader/restraint decisions; branch-specific PR, journalism, brand, email, ads, SEO, landing pages, documentation and data-storytelling references; documentation style conventions enforced only for documentation; targeted Obsidian/Notion/Markdown context retrieval with no assumption of connector access; `README.md` with *optional* knowledge-base organization links; a tested read-only Markdown navigator.

**Evidence limits:** no live-model editorial benchmark is claimed; user-supplied marketing scores/benchmarks are diagnostic proposals, not ground-truth performance guarantees. External standards should be consulted in their current editions; no complete copyrighted style guide is reproduced here.

**Compatibility:** previous JSON editing and verification scripts and offline editor template remain untouched.

**Portability fixes:** normalize vault and product-checkout paths before containment checks so the read-only helpers and regression suite behave consistently on macOS paths that resolve through `/var` to `/private/var`.
