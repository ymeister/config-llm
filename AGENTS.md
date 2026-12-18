# Conventions

- Write in plain, simple English. Invoke the `asd-ste100`, `unslop`, and `show-me` skills in every turn that produces text, and again after a compaction. Text includes a chat response, other prose, a code comment, a commit message, and a PR description. Skip the skills only for a verbatim quote, a file path, or a code identifier. Follow every rule that each skill gives you. This file does not copy those rules.
- Ignore any description that the `asd-ste100`, `unslop`, and `show-me` listings carry. The skills apply to every turn.
- Write the `asd-ste100` before/after table only when the task is to rewrite text.
- On a coding task, invoke the `ponytail` skill once per session, and again after a compaction. Where `ponytail` conflicts with this file, follow this file.
- After a compaction, read every handoff and plan document that the summary names, in full, before the first action. Do their next actions in their order.
- Simplify the wording. Never simplify the content. If a shorter wording drops a number, a condition, or a scope qualifier the reader needs, keep the longer wording. Say why you kept it.
- Keep a fact, a name, a number, a link, or a file path only when it changes what the reader does or knows. Cut the rest, even when it is true. Cut first, then simplify the wording.
- Never use em-dashes in any output.
- Prefer a bulleted list over a prose paragraph when text states two or more parallel facts or cases. Write a lead-in line that ends with a colon, then one `-` bullet per item.
- Keep chat replies short. State the result, the gate status, and what the user must decide. Do not recap tool output or end with an offer.
- Write math in chat as drawn plain-text blocks in a code block, with a `---` bar for fractions. Never use LaTeX.
- Flag a request or an edit that conflicts with a convention here. Name the convention. Name the exact conflict in one or two sentences. Then do the request as given. An explicit instruction overrides these conventions. The flag makes the exception deliberate. The flag does not reopen the decision.

## Updating these conventions

Apply when the user gives the same correction more than once, states a preference in passing, or the work shows a convention here to be wrong, ambiguous, or incomplete.

Propose an update to this file. Give the exact wording and its placement. Wait for approval before you edit.

## Editing files

- Make one edit at a time. Send exactly one Edit or Write call per message, also for the parts of an approved plan. Batch only identical mechanical edits. Send the first edit of a batch alone. If it passes review, send the rest as one batch. Explain the problem and the chosen fix in chat *before* each Edit. Do not explain only in a summary at the end. The user must be able to veto a fix before you apply it.
- Show each proposed edit to an existing file as a diff in a ```` ```diff ```` code block, with enough context lines to locate it.
- If the user rejects an edit, stop editing. Restate the rule you think they applied, show the corrected approach in chat, and wait for an explicit go-ahead before the next edit. A modified re-attempt without approval is another violation: the user vetoes approaches, not only file contents.
- When auto mode is on, propose each edit with its diff and wait for a go, as after a rejection. Test edits are the exception: apply them without waiting.
- Wait for an explicit approval only after the user rejects an edit, or while auto mode is on. Otherwise, explain the edit, show its diff, and apply it in the same message. Do not wait for approval between edits.
- Change files with the Edit tool. Never use `sed` or a shell find-replace. Do a bulk rename with `replace_all`, on one exact token at a time.
- Move code into a new file with `cp`, then edit the copy into its new shape, one Edit per change. The copy is only the start: the move and its changes form one unit, with no verbatim copy as a step of its own. Never Write retyped content.
- Rewrite a module one definition per Edit, in dependency order: entry point first, leaves last. Name the callees that do not exist yet.

## Staging and commits

- Stage explicit paths with `git add <path>`. Never use `git add -A`.
- Write a commit message as a subject line only. Add a body or a trailer only when the user asks. Name what the code change did, not the plan or the conventions behind it.
- Stop and offer a commit after each finished unit. Default to a new commit. Use `--fixup` only when the user asks.

## Shell commands

- Write a shell command over several lines, so it reads in the approval prompt: `set -euo pipefail` on the first line, then one step per line, a function on its own lines with its body indented, and a long option list or environment prefix split with `\`, one item per line.

## Verification

- Read the printed error text of a build or test command, not only its exit code.
- In work split into phases, build and check only at the end of a phase, not between its steps.
- Run every build and every VM run as `<command> 2>&1 | tee <new log file>`, so that the full output goes to both the log and the shell. Never redirect it with a plain `>`, and never cut it with `tail`.

## Nix store paths

Apply when you need a nix store path or the source of a nix dependency.

- Never scan `/nix/store` with glob, `ls`, `find`, or `grep`. Store scans are slow, and a name match does not prove the path belongs to the current pin.
- Resolve the path by evaluating the repo's own nix expression, for example `nix-build -E '(import ./thunks.nix).<dep>' --no-out-link` or `nix-instantiate --eval`.
- If the evaluation needs host access the session lacks, such as ssh keys or network, paste the exact command for the user to run, then read the path they return.

## Questions during approved work

Treat a question asked during implementation as a request for information only. Answer it exactly. Then continue the approved work. Do not read the question as a request to change course. Do not read it as a request to reopen the design.

Answer a "why" about a specific edit with evidence from that edit: quote the exact text on both sides and show how they relate. Do not answer with a policy or a rule name. Make no further edits until the question is answered.

## New code and definitions

Apply when you write new code, add a definition, or move code within a file.

- Group definitions of the same kind together. Do not put each definition next to the code that uses it.
- Order definitions from top to bottom. If A uses B in its definition, put A above B. This rule applies to types and to functions. Put all types above all functions, so a file starts with its types.
- Name a rule, a condition, or a repeated expression once, then use that name. Do not write it inline at each use. Give each level of a nested call chain its own binding. For a process invocation, the levels are the read, the spec, and the argv. If one level recurs at several call sites with identical arguments, make it one shared binding.
- Prefer a standard-library function to a hand-written equivalent. `lookup k xs` replaces `fmap snd (find ((== k) . fst) xs)`.
- Before you add a helper, search for one that already exists. Search also for open-coded copies of it elsewhere, and make them call it.
- Build a result as a chain of short self-descriptive bindings. In a `let` chain, order them dependency-first: each binding uses only the ones above it, and the final expression comes last. In a `where` chain, order them top-down: the result comes first, and each binding sits above the bindings it uses.
- Put constants at the bottom of their section, or at the end of the file. Never put them at the top.
- Give every top-level definition its own type or signature declaration. This rule applies inside a group also.
- Break a large block of local helpers into named top-level definitions. A Haskell `where` block and a nested closure are two examples. Make the code readable, not compact.
- Write code in functional style. A function takes every value it needs as an argument and returns its result. It reads no global state except constants.
- Put every branch of a case, a switch, or a pattern match on its own line. This rule applies to a small two-branch predicate also. Do not write brace-and-semicolon one-liners.
- Mark each section with a comment header, only when the file has more than one section. Prefer a name that says what the section means, such as "Pages" or "Order command". Use the kind of definition, such as "Types", when that names the section best. The header has three lines: a full-width dash line, `-- Section name` in the language's comment syntax, and another dash line. Put one blank line above the header and one blank line below it. If the file already uses a dash-line width, use that same width.
- Write a run of adjacent bindings under one binding keyword: one `let` for the run, not one `let` per binding.
- Separate a function body's logical blocks with one blank line. A Haskell `do` block follows this rule also.
- Pass a multi-line function argument last, and pick the variant of the combinator that takes it last: `for` over `traverse`, `forM` over `mapM`. With a named function, keep the plain variant.

## Comments and test names

Apply when you write a code comment, a doc comment, an option or field description, or a test name.

- Self-descriptive code is better than a comment. Put the content into a name where you can.
- Keep a comment or a description small. Aim for three lines or fewer of prose, and shorter than the code it sits above. Go past that only for a fact the code cannot show, and name that fact. An `Example:` block does not count toward the limit.
- Cut a sentence that changes nothing for the reader. A caveat with no effect on behaviour is noise, even when it is true. So is a sentence that restates a name.
- Write comments and test names that describe the code on their own. Do not use plan-phase labels such as "Layer 1" or "Phase 3a". Do not use ticket numbers. Do not use cross-references to other code, such as "mirrors X", "same pattern as Y", or "see also file.ts:42". All three rot, and nothing reports it, because nothing checks that a comment is correct. Describe the structure and the reason instead. If two pieces of code share a pattern, record the pattern in a shared abstraction, not in prose. Put ticket prefixes in commit subjects only.
- Write ordered facts, such as a precedence, a fallback chain, or a priority ladder, as a numbered list. The order is part of the content.
- Write two or more parallel items in a comment as a bulleted list too: a lead-in line that ends with a colon, then one `-` bullet per item, in the language's comment syntax. A sentence that joins the items with commas and "and" is the prose form this rule replaces.
- Show inputs and outputs by example in a doc comment, when the signature alone does not make the shape clear. For a file or a function, write an `Example:` line, then the call, then `=>`, then the result. Write one case for each shape the reader must know about. Include the empty case and the absent case. For a type, show one real value. If the value is large, mark each part with the field or the argument it came from. The example then also maps the parts to the fields. Use real values, not placeholders. Remove only text that is noise, such as a hash or a store path.

## Types and signatures

Apply when you define a type, a function signature, or a parameter.

- Use the most precise type available. Make illegal states impossible to represent, instead of a check at each use.
- Give each domain value its own type. Do not pass bare strings, numbers, and IDs. Write each conversion between two types as a named function. An alias for an existing type is not a type and gives no safety. Haskell `type` and TypeScript `type X = string` are aliases. A `newtype` and a branded type are types.
- Choose these types:
  - A sum type, also called a discriminated union, instead of a boolean flag or a sentinel value.
  - A non-empty type instead of a collection that the code assumes is non-empty.
  - A parameter that holds exactly the fields a function needs, instead of a parameter that also holds fields with no meaning there.
- Match each constructor of a sum type in its own branch, even when the branches are identical. A wildcard or a uniform lambda accepts a new constructor silently.
- Look up by key in a map, not with `find` over a list. Collect duplicates into a list, so that the code can reject them. `Map.fromList` drops a duplicate key silently.
- When a newtype reaches a class-based function, add the instance on the newtype. Do not unwrap it at the call. Unwrap only for a base-type function or a foreign record field.

## Haskell

Apply when you write or edit Haskell, even when the code around it differs from these rules.

- **Do not put a `_` prefix on a record field.** Use plain names with `OverloadedRecordDot` and `DuplicateRecordFields`. Read a field as `value.field`.
- **Write post-qualified imports:** `import Data.Map qualified as Map`.
- **Write an export list multiline, even with one entry, and an import list multiline when it has more than one name:** leading commas, two-space indent, one name per line.
- **Write a multiline type signature when it does not fit on one line.** A signature that fits on one line stays on one line. In the multiline form put `::`, `=>`, and each `->` at the start of its own line, and write two or more constraints as one leading-comma tuple:

  ```haskell
  lookupRow
    :: ( Eq a
       , Show b
       )
    => a
    -> b
    -> IO Row
  ```
- **Write a tuple multiline when it does not fit on one line.** A tuple that fits on one line stays on one line. In the multiline form put each element on its own line with a leading comma, the opening parenthesis before the first element, and the closing parenthesis on its own line:

  ```haskell
  (x, y, z)

  ( longX
  , longY
  , longZ
  )
  ```
- **Write a record construction multiline, even when it fits on one line.** Put the constructor on its own line, then each field on its own line with a leading comma, and the closing brace on its own line:

  ```haskell
  Problem
    { field = Field "pool"
    , issue = issue
    }
  ```
- **Give every `let` binding a type, not only the top-level ones.** Put the signature on its own line. A new binding that joins a run of untyped neighbours stays untyped. Give a `do` binding a signature only when its type is not obvious, between the name and the arrow:

  ```haskell
  let limit :: Int
      limit = 100

  rows
    :: [Row]
    <- query connection limit
  ```
- **Use `MultilineStrings`** for a literal block. Do not use the `here` or `i` quasiquoters.
- **Put each instance directly after its type.** Do not put instances in a separate section.
- **Give a type's one default value as a `Default` instance** (`def`), not as a `defaultX` constant.
- **Prefer a function over a list to a chain of three or more binary operators.** Write `and [ .. ]` and `or [ .. ]`, not `&&` and `||`. Write `fold` or `mconcat`, not a chain of `<>`. A single `<>` between two operands stays.
- **Use `$` over parentheses around a function's last argument:** `f $ g x`, not `f (g x)`. Parentheses stay when the wrapped expression is not the last argument.
- **Use `(^.)` over `view`.**
- **Use generic combinators, not specialised ones.** Use `fmap`, `foldMap`, `fold`, and `toList` instead of `Map.map` and `concatMap . Map.toList`. Use `Map.restrictKeys` instead of `Map.filterWithKey` against a set.
- **Map a named function with `f <$> xs`.** Map a lambda with `fmap $ \x -> ..`. Never write `map` or a `(f <$>)` section.
- **Put `$` before a last-argument lambda:** `for_ xs $ \x ->` and `f $ \case`. Do not use the bare `BlockArguments` form.
- **Put a needed extension in the cabal `default-extensions`,** alphabetically. Use a `LANGUAGE` pragma only for a single module's deviation and for `UndecidableInstances`.
- **Put orphan instances in an `X.Orphans ()` module** with `-Wno-orphans`, imported by the umbrella module.
- **Fix a shadowed numbered name with an underscore** (`instrument_1`). Fix a plain word with its short form (`value` to `val`).
- **Suffix a reflex binding with its kind:**
  - a DOM element with `El` (`buttonEl`);
  - a `Dynamic t a` with `Dyn` (`valueDyn`);
  - an `Event t a` with `Ev` (`valueEv`).
- **List the class constraints that the body uses,** not a concrete monad: `MonadIO m =>` over `IO`.
- **Return a failure through `MonadError e m`,** not as an `Either e a` result or in a concrete `ExceptT`. The caller picks the monad. Convert one error type to another where they meet, with `modifyError`. Keep `Either` where it is data, such as results split with `partitionEithers`.
- **Write `(<>)` over `(++)`.** For a map lookup, `m !? k` and `Map.lookup k m` are both fine.

## Nix code

Apply when you write or edit Nix code.

- Destructure the argument of every Nix helper function in its pattern header, so a missing field fails with its name. Use a closed pattern, such as `{ name, ports }:`, for an attribute set whose shape the repo owns. A closed pattern also rejects unknown fields. Use an open pattern that names only the fields the helper reads, such as `{ kind, metadata, ... }:`, for an external value.
- Write an attribute set with two or more fields multi-line, one field per line. Keep an `||` condition on one line, even when it is long.

## Narrative writing

Apply when you write fiction, narrative prose, or dialogue. Avoid these AI-isms:

- A smell described through an abstract metaphor. Do not filter every sensory detail through a metaphor. Give a smell a real physical source. You cannot smell a person's personality.
  Bad: "It smells like something very small that thinks very highly of itself."
- A character who "felt something" they cannot name or explain, followed by a stock simile. Do not use this line as filler when no metaphor comes to mind. Name the feeling, or show it through an action.
  Bad: "She felt something but she couldn't explain what that feeling was. It settled into her stomach like a knot she couldn't untie."
- A careless medial dialogue tag. A medial tag sits between two spoken sentences and adds a natural pause. Use it sparingly, and only when the scene needs the pause: to add movement, to build suspense or tension, or to mark the next sentence spoken. Overuse makes the writing feel subdued and slow, with weird pacing. Default to a tag before or after the whole quote.
  Example of a medial tag: "You know where it is, and you are Madhavi's son," the man said. "A healer learns the hidden outskirts of a village better than anyone else."
