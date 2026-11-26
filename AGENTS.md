batman-adv patch guidelines
===========================

These rules apply to any code, commit message or cover letter touching
net/batman-adv, include/uapi/linux/batadv_packet.h or
include/uapi/linux/batman_adv.h. They come on top of the top-level AGENTS.md
and Documentation/process/coding-assistants.rst from
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git.

Required reading
----------------

Do this before any other step. This includes reading code, editing
files and writing commit messages. It applies to every task, also to
small ones like a revert.

1. Find a checkout of
   https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git.
   Ask the user for the path when none is known. Fetch the files from
   git.kernel.org when there is no local checkout.
2. Read AGENTS.md in the top-level directory of that tree. Read the
   whole file.
3. Read every document which it names for AI coding assistants. Start
   with Documentation/process/coding-assistants.rst.
4. Repeat step 3 for each document read this way. Stop only when no
   unread document is left.
5. Read the whole documents. Do not search them for keywords. Do not
   rely on what you remember about them. They change.
6. Read the subsystem profiles. These are the documents in the "P:"
   lines of all MAINTAINERS entries which cover the touched files, not
   only of the "BATMAN ADVANCED" entry. Use
   `scripts/get_maintainer.pl --sections -f net/batman-adv/ net/` to
   find these entries. At the moment, this is at least
   Documentation/process/maintainer-netdev.rst.
7. Start the first reply with the list of files read and the commit ID
   of the kernel tree they came from.

When a rule there conflicts with a rule in this file, the rule in this
file wins for batman-adv. The Signed-off-by rule of
coding-assistants.rst is never overridden.

Code style
----------

* Declare one variable per declaration. Never write `int a, b;`.
* Sort each block of local declarations by line length, longest first
  (reverse christmas tree). If an initializer depends on a shorter
  declaration, drop the initializer and assign the value as first statement
  after the declarations.
* Run `scripts/checkpatch.pl --strict` on every patch.

Code comments
-------------

* Add a comment only when the code is not obvious by itself, e.g. a locking
  rule, an ordering requirement or a non-trivial reason for a workaround.
* Keep it as short and simple as possible, but do not cut the reasoning a
  reader needs, e.g. for locking rules or races.
* Do not restate what the code does. Do not narrate the change, and do not
  add comments like "fix for ..." or "new helper to ...".
* Remove any comment that does not carry information, but only in the lines
  being added or touched. Do not drop unrelated existing comments.
* Every non-static function and every non-trivial static function in
  net/batman-adv has kernel-doc. Keep this for new functions and update it
  when the behavior, the parameters or the return value change.

Commit messages and cover letters
---------------------------------

Human readability comes first. A reviewer should be able to understand the
problem and the fix from the message.

* Use short and simple sentences. One idea per sentence.
* Skip filler and long background.
* Prefer a small chart or call trace over a long paragraph, see "Visual aids"
  below.
* Drop any sentence the reviewer does not need to understand the change.
* Do not use the [BUG], [CAUSE] and [FIX] section tags for simple bugs. Write
  plain paragraphs instead. Keep the tags only for complex bugs, where the
  symptom, the cause and the fix each need several paragraphs.
* When a fix has several independent parts, a short bullet list (one bullet
  per function or case) is fine.
* Follow the style of the existing batman-adv history:
  * The subject starts with "batman-adv: ". Add the component prefix when
    the change is limited to one feature, e.g. "batman-adv: tt: ",
    "batman-adv: bla: ", "batman-adv: dat: ", "batman-adv: mcast: ",
    "batman-adv: tp_meter: ".
  * The rest of the subject is lower case, imperative and specific, e.g.
    "batman-adv: tt: requeue DEL of pending local entry after failed
    allocation".
  * Keep lines within 75 columns. Quoted text (dmesg, error messages, stack
    traces) has no limit and must not be folded.
  * Add a "Fixes:" tag for bug fixes. It must point to the mainline commit
    which introduced the bug. Look it up in a full Linux tree, not in the
    batman-adv module repository.
  * Check `git log -- net/batman-adv` for recent examples before drafting.

Visual aids
-----------

Prefer anything that makes the message easier for a human to read. An ASCII
chart is a good choice when it explains the problem faster than prose, e.g.:

* A race. Show the race window, do not describe it in prose only.
* An error handling bug in a function, seen from several call sites.
* A call chain across layers, where the bug only shows on a certain path.
* The order of steps in a TT commit, an OGM/ELP period or a BLA period.

Chart rules:

* Function names only, no file paths or line numbers.
* Show only the functions that matter.
* Describe a state or outcome with plain text under the function name.
* For a race, use one column per racing context (CPU, worker, softirq), side
  by side.

Follow the style of the examples below.

Example, a race:

```
 CPU0 (tt_work)                         CPU1 (tx)
 batadv_tt_local_commit_changes_nolock()
 |-takes the queued changes
 | Initial ADD of the client is on
 | its way to the other nodes
 |                                      batadv_tt_local_add()
 |                                      \-batadv_tt_local_refresh()
 |                                        BATADV_TT_CLIENT_NEW still set,
 |                                        second ADD is queued
 \-clears BATADV_TT_CLIENT_NEW
   Too late. A following DEL must not
   drop the second ADD.
```

Example, an error handling bug. The entry is modified before the event is
queued, then the event is dropped:

```
 batadv_tt_local_add()
 \-batadv_tt_local_refresh()
   \-batadv_tt_local_refresh_locked()
     |-stores the new flags in the entry
     |
     \-__batadv_tt_local_event()
       Allocation fails, event is dropped silently.
       The local table no longer matches the announced one.
```

Versioned patches
-----------------

* Always provide the full history, not only the changes of the last version.
* List every version, newest first, e.g.:

  ```
  Changes in v3:
  - Rename the helper to xxx()
  - Add a missing lock in yyy()

  Changes in v2:
  - Fix the build failure on 32-bit
  ```

* Put the history in the cover letter, or after the "---" line for a single
  patch. Do not put it in the commit message body.
* For a series, keep the cover letter history complete. For a patch changed
  in a later version, also keep that patch's own history after its "---" line.

Submission
----------

* Send patches to b.a.t.m.a.n@lists.open-mesh.org. They are tracked in
  https://patchwork.open-mesh.org/project/batman/list/
* Fixes for bugs in released kernels go to the "stable" branch, everything
  else to "main". Say which one in the cover letter when it is not obvious.

Sashiko review
--------------

Sashiko posts AI-generated review for patches sent to the mailing list. The
batman-adv list is at https://sashiko.dev/#/?list=org.open-mesh.lists.batman

* The submitter should check Sashiko for bug reports on the posted patches.
* If a report is valid, address it in a newer version. When a report leads
  to a separate fix, credit it with
  "Reported-by: Sashiko <sashiko-bot@kernel.org>" and a "Closes:" tag with
  the link to the report.
* If a report is wrong, it can be ignored. A reply on the mailing list only
  makes sense when the report is complex or the reason is not obvious.

Testing steps
-------------

* For minor and simple bugs, there is no need to add any testing steps. This
  applies to the commit message and to the text after the "---" line.
* A minor bug is one that does not affect normal use cases, e.g. an
  unlikely error path, a corner case that needs fault injection, a
  tracepoint or a debug-only problem.
* Testing steps are only appropriate for a complex bug that can be hit in
  normal use or has a deep impact, and also when they help the reviewer to
  reproduce it. Describe the mesh setup (nodes, links, routing algorithm,
  bridges or VLANs) only as far as it is needed.
