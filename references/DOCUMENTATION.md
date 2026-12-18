# Documentation: the reader's job and usable technical truth

Load for every documentation artifact: README, documentation home page, quickstart, tutorial, how-to guide, reference, explanation, glossary, API or CLI docs, contributing guide, pull request template and release notes. Do not carry these conventions into emails, public relations, marketing, fiction or journalism.

## Which style applies

1. **The project's own documentation style guide**, when the brief, the repository or the connected knowledge base contains one. It governs spelling, capitalization, terminology and formatting for this project, within its stated scope. Record where it came from, as [PROJECT-CONTEXT](PROJECT-CONTEXT.md) describes.
2. **Otherwise, these defaults:** US English; sentence-case headings, with no inline code in them (write a name as plain text in a heading and as code in the sentence under it); link labels that say where the link goes; clear lists; code blocks that a reader can copy and run, with no shell prompt or stray output mixed into the commands; an abbreviation spelled out on first use, then abbreviated.

Do not import an unrelated organization's house style into a project that has its own. Terminology the project defines (a terminology table, a glossary, a product's own capitalization) beats a general preference.

## Admonitions

Choose an admonition by what happens to a reader who ignores it, not by how much the writer wants it seen. Unless the project's own documentation style guide defines admonitions differently, use this scale:

| Directive | Use it for |
|---|---|
| `note` | Something the reader should notice. Nothing breaks if they skip it, but they might get confused, miss a requirement or do extra work. |
| `important` | Something the reader must know or do, because their success depends on it. |
| `caution` | A risk: if the reader isn't careful, something could go wrong. Ignoring it has real consequences, and they can recover. |
| `warning` | A serious consequence the reader can still recover from. |
| `danger` | Harm that can't be undone. |
| `error` | A failure mode the reader may run into. |

Never use `tip` or `hint`. Fold their content into the text, or make it a `note` if the reader should notice it.

Place an admonition before the step it governs. A reader who has already run the command can't act on it.

`caution` and `warning` both describe something the reader can recover from. Tell them apart by the cost of recovering. After a `caution`, the reader repeats a step or fixes a setting. After a `warning`, something outside the page is affected: a running service goes down, access can't be taken back for a while, other people's work is disturbed.

Judge an admonition together with what stands around it:

- Two boxes in a row about the same thing are one box. Merge them, and give the result the level of the stronger one.
- A box that tells the reader to do something is a step. Make it a step, or part of the step it belongs to. The same goes for a box that says how to choose a value the reader is about to type.
- A requirement goes in the page's requirements list. A box above the first step is the wrong place for it.
- A box that repeats the sentence before it goes. So does the third statement of the same limit on one page: say it once, before the reader acts.
- The same kind of statement gets the same level on every page. If "follow this section only if ..." is `important` on one page, it is `important` on all of them, and worded the same way so readers learn the pattern.
- A box whose only content is a link is part of the sentence it follows.

If you don't know what happens to a reader who ignores the box, you can't choose its level. Ask the author or the engineers, and leave the level alone until they answer. The same holds before you strengthen a limit the page states ("must", "only", "not supported"): the page saying so is not evidence that the product still behaves that way in this version.

The scale applies to tutorials, how-to guides, reference and explanation pages. Release notes and changelogs keep the project's own habit, such as a box for the release date, unless the project asks for the scale there too.

## Code blocks

Keep what the reader runs and what the reader sees in separate blocks.

| Block | Mark it as | Copy button |
|---|---|---|
| A command to run, or a file to create | The language it is written in: shell, YAML, Python, the query language | Yes |
| Output: what a command prints or a request returns | Plain text | No |

Nobody pastes output into a terminal, and shell highlighting colors words in it at random. An agent reading the page also needs to tell the two apart. Introduce an output block with a sentence that says it is output, such as "The command prints:". Never put a command and its output in one block, because the copy button takes both.

How to drop the copy button depends on the toolchain: many copy-button extensions skip a block that carries a class the project chooses. Use the project's existing way, and say so if it has none.

A long command is broken across lines so that all of it is visible. A flag that sits past the edge of the block is a flag the reader doesn't see.

## Classify the page by what the reader is doing

The [Diátaxis](https://diataxis.fr/) distinction classifies content by the reader's need, not by its technical subject:

| Reader question | Type |
|---|---|
| "I'm new; show me." | Tutorial |
| "How do I…?" | How-to guide |
| "What exactly is…? What are the options?" | Reference (a glossary is reference) |
| "Why is it like this? How does it work?" | Explanation |

If one page mixes types, edit only where the mixture blocks the reader, for example a how-to that stops for three paragraphs of design history before its first step. Suggest moving the material to the right type and linking it; do not rewrite the whole page.

## Per-artifact checks

When the edit turns on the structure of a specific artifact (a tutorial, how-to guide, reference page, explanation, home page, glossary, contributing guide, pull request template or release notes), load [DOCUMENTATION-ARTIFACTS](DOCUMENTATION-ARTIFACTS.md). Skip it for sentence-level edits.

## Verify product claims separately from style

Search the available docs and source first. For commands, flags, outputs, UI labels, API arguments, versions and expected results, use authorized evidence and [PRODUCT-VERIFICATION](PRODUCT-VERIFICATION.md). Two pages of the same docs set that agree are one claim, not a claim and its confirmation.

## Links

- The link text names the page it opens. Two different link texts on one page that open the same address mean one of them names something else.
- For a third-party tool or concept, link the project that maintains it, not a vendor's product or another distribution's documentation.
- A link that redirects is worth fixing even when it still lands on the right page. Check that it does: a moved site often sends every old address to its front page.
- When the page gives an outside issue as the reason for a step ("needed because of this bug"), name the issue in the link text and say which versions the step applies to. If the issue is closed, ask whether the step is still needed before you touch it. Reading the source only corroborates a claim; running it observes behavior. Label anything untested `unknown` or `not checked`. Never invent a successful command, its output or a UI screen.

## Paired decisions

**Edit, missing precondition:** the first command requires a token the page never introduces, and the linked setup notes explain how to get one. Add the shortest accurate prerequisite and link, keeping the tested spelling.

**Edit, heading:** an H2 called "Introducing The Powerful New CLI" explains a single flag. Replace it with a sentence-case heading that names the task, unless the project's own guide says otherwise.

**Leave, functional command:** a verified `curl` example is terse and correct. Don't replace it with a conceptual introduction or rename its parameters for consistency.

**Leave, style vs truth:** the actual CLI flag uses an underscore. Keep the flag even if the prose prefers hyphens; code is not rewritten as English.

**Leave, project spelling:** the project's guide specifies British English. Keep "initialise"; the US default applies only where the project has no guide.

**Edit, tutorial with no exit:** a tutorial ends on its last command. If the author agrees, add a short recap and next steps, and a tear-down section when the tutorial created VMs, containers or files.

**Leave, tour tutorial:** a tutorial walks through several unconnected features with no single end product. If each activity stands alone and they grow in complexity, it is a tour, not a broken tutorial.

**Edit, admonition too weak:** "The model name must be `kubeflow`." sits in a `note` after the `juju add-model` command. The deployment depends on that name, so make it `important`, and move it above the command so the reader sees it before acting.

**Edit, admonition too strong:** a `warning` says that an optional flag prints more output. Nothing goes wrong if the reader ignores it, so make it a `note`, or plain text.

**Edit, two boxes in a row:** a `note` says which form an endpoint address takes, and the `note` after it says not to put the bucket name in front. Both govern the command above them. Merge them into one box at the level the pair needs, and move it above the command.

**Edit, a box that is a step:** after a two-step procedure, a `warning` says "Make sure the connector configuration uses the new address". That is the third step. Write it as step 3, with its command.

**Leave, level unknown:** a `note` says a restore must run in a given order. Nobody has said what goes wrong otherwise. Don't raise it to `warning` on a guess. Ask what happens, and choose the level from the answer.

**Leave, release notes:** the release notes open with a box that gives the release date, as every earlier release page does. The scale doesn't govern release notes. Keep the project's habit.

**Edit, output with a copy button:** "You should see output similar to this:" is followed by a shell block that holds a table of services. Make it a plain-text block with no copy button. If the block also holds the command that produced the table, split it in two.

**Edit, code in a heading:** a heading reads "Configure the `strict` policy", and the policy name renders in a different size from the rest of the heading and in the page's contents menu. Write "Configure the strict policy" in the heading, and keep the code font for the name in the text below.

**Edit, glossary drift:** a how-to defines "instance" in a paragraph, differently from the glossary. Replace the paragraph with a link to the glossary entry, and raise the conflict if the two definitions disagree on facts.

## Sources

- Diátaxis: https://diataxis.fr/
- Sphinx directives, including admonitions: https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html
