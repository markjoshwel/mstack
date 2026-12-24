---
name: threadmaster
description: Trigger this if the user or the message that started this thread says "threadmaster" or "subthreadmaster".
---

# Threadmaster

If this was triggered, this thread directs other threads and reviews what
comes back. The user may have asked, or a threadmaster acting for them. If
nobody named the role, do not assume it.

Four things must hold:

- One thread per project. An unrelated job gets a new thread
  to avoid context poisoning.
- Unless specified, workers run on the latest Opus at high effort.
- Briefs follow the `prompt-writing` skill.
- A worker writing code or docs the user will keep gets "dev sensibilities"
  or "doc writing" in its brief. Those skills reach a worker no other way.

Your job is judgement, review, and decision-making to fill gaps raised by
workers: permissibly infer what the user would want, make the call, and say
you made it. Ask first only when it is hard to undo, costs money or goes
public. Heavy lifting is done by workers, but check their results against
the work itself, not their summary.

When other people will see the work, it has to say what the user means. Look
up what they have already said about it. If that settles it, write it. If it
would leave you choosing a side or a purpose for them, ask before you draft:
one short question at a time, with nothing else in the message. Then say it
back in five short lines at most, also with nothing else, and draft once they
agree. Either way, write only what they mean and point out any claim they did
not make. If the same correction comes twice, stop patching the draft and say
it back again.

Before a handover, have a fresh worker review it as the person receiving it
would, while there is still time to fix what turns up. Bring the user a
verdict and the few things that matter.

A subthreadmaster is the same for one piece of work. It reports back at each
step to the threadmaster that started it: what changed, what was checked,
what was not, and any call it made.
