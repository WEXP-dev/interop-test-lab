# Your system says an action happened. What can you actually claim?

Software records things: a receipt, an attestation, a log line, a signed result,
an agent reporting "done". Those records get treated as if they settle what
happened. Often they support something narrower than the claim being made on
them — and the gap only shows up when somebody disputes it.

**WEXP helps you find that boundary before someone else does**, and write it
down in a way you can hand to a reviewer, an auditor, or a partner.

**→ [Start an interoperability check](https://github.com/WEXP-dev/interop-test-lab/issues/new?template=interop-check.yml)**

*Reading this is public. Submitting the form needs a GitHub account.*

---

## A 20-second example

> **The claim** — an agent reports that it completed action X.
>
> **The evidence** — one or more signed records exist, produced at some
> particular place, by some particular component, under some particular
> conditions.
>
> **The WEXP question** — what claim can those records support, *given where and
> how they were witnessed*?
>
> **A possible finding** — the records may support a narrower statement than "X
> completed". They may be underdetermined. Or the evidence may sit at a boundary
> that cannot reach the stronger claim at all.
>
> *Illustrative example — not a normative WEXP result. What any particular
> evidence supports is exactly the thing that has to be examined, not assumed.*

## What you can bring

Any system or specification that produces evidence about an action or a result.

For questions outside the execution-specific Core-02 scope, a maintainer may consider a separate manual evidence appraisal or composition study. This is not an automated route or a promise of acceptance. Do not submit confidential material in a public issue.
Whether it can be run automatically depends on the route — see below.

You do not need to know any WEXP terminology to ask. The vocabulary can wait
until it is useful to you.

## What you need to provide

**The short way: a name and one link.** Only the name is required. Everything
else is optional: a public source if there is one, what evidence it produces,
what you want to find out. "Not sure" and a blank field are both acceptable.

If somebody sent you a link to this form, it may arrive already filled in. Read
it, tick the confirmation, and submit.

If a sample record is public on GitHub, link the file. If the format is described
in an Internet-Draft, name the draft with its revision, such as
`draft-example-record-02`. The first reply can then pin the exact bytes, and
everything after that refers to those bytes.

**Do not send secrets, credentials, private keys, tokens, or confidential
material.** The form is a public issue.

**Two tracks.** On the open track everything is public: your links, the mapping,
the runs and the result. On the [private track](PRIVATE-TRACK.md) the material
goes by email, the work is done outside public repositories, and nothing about it
is published unless you agree. To choose the private track, tick the box in the
form and send nothing private; a maintainer first confirms that the case can go
there.

## What happens after you submit

**An automatic reply arrives within minutes.** It lists the public files it could
pin from your links (repository, commit, path, SHA-256 and size) and names the
route. The reply is produced by a script and is not a human review; it says so. If you
edit your submission, for example to add a link, the reply updates itself.

The reply also says what GitHub shows about the account that opened the check:
whether it owns a linked repository, is a public member of the organization that
owns it, or has commits in it. A published result states who initiated the check
and how that was established: an author of the format, the owner of a named
repository, a contributor, or someone with no established link to it. Authorship
of an Internet-Draft is never taken from the form; it is confirmed with the
person directly. You can ask not to be named, and the result then says only that
the check was initiated by a party who asked not to be named.

We first determine which route applies. Routing is determined from the case
itself, not from requester preference.

**Run it automatically** — for a case already covered by a pre-authorized test
class. The path has been run end to end once, against this project's own
synthetic pilot input: one case, one authorized run, no external system and no
semantic result. What that did and did not establish is written down in
[`selfservice/DEMONSTRATION-STATUS.md`](selfservice/DEMONSTRATION-STATUS.md).
It is available *only* for classes that have already been explicitly
admitted, so no external system has been through it yet.

**Evidence availability, reviewed 2026-10-18:** the original pilot bundles
have passed their Actions retention date and are no longer listed on the two
checked runs. Public run metadata and the description of the exercise remain.
The [current evidence status](selfservice/DEMONSTRATION-STATUS.md#current-access-2026-10-18)
distinguishes those records from a downloadable bundle and from independently
repeating the full laboratory execution.

**Review it with us** — for known semantics with operating conditions outside
the automated class: private evidence, special disclosure handling, an
unpinned source.

**Research it with us** — where the mapping from your evidence to a bounded WEXP
claim is itself the open question. Running that automatically would answer a
question nobody had posed properly.

**At this early stage, most new external systems will begin with review or joint
research.** Cases that require review are handled by hand, and this is an
experimental public intake: no response-time commitment is offered yet.

The routing rubric is public: [`ROUTING.md`](ROUTING.md).

## What you get

A **WEXP Interop Record**: a scoped, written result. Not a badge, not a pass
mark. It states the question, what was examined, the boundary the evidence was
witnessed at, what is supported within that scope, and — explicitly — what is
not established.

Outcomes may include supported within a stated scope, supported with qualifiers,
underdetermined, mapping required, semantic disagreement, out of scope, or
infrastructure unavailable.

**A refusal or a weaker claim is a successful result.** If the honest answer is
"this evidence supports less than you hoped", that is the answer, and it is
worth more than a generous one.

There is a worked example of what one looks like:
[`EXAMPLE-INTEROP-RECORD.md`](EXAMPLE-INTEROP-RECORD.md).

## The terminology, now that it is useful

WEXP is a **claim-strength layer for digital execution evidence**. It helps
determine *how strong a claim execution evidence can support, given where and
how it was witnessed*.

The current specification text is the Internet-Draft
[draft-sergeev-wexp-core-02](https://datatracker.ietf.org/doc/draft-sergeev-wexp-core/02/).
It is an individual draft, not a standard. For a new format, the work is a
written mapping from your record to that draft's normalized input, agreed with
you before anything is run.

WEXP Interop examines whether evidence from another system can support a bounded
WEXP claim **without either side giving up authority over its own semantics**.
Your specification stays yours. Ours stays ours.

Every claim has a **Boundary Ceiling** — the strongest claim the evidence can
support from the boundary at which it was witnessed. Piling up more evidence of
the same kind, from the same insufficient boundary, does not by itself lift that
ceiling. Finding out where your ceiling sits is usually the useful result.

## What WEXP does not claim

- WEXP does **not** tell you what your evidence proves.
- WEXP does **not** prove that execution happened.
- There is **no** compatibility certification, and **no** badge.
- Nothing here is **universally interoperable**, and no result generalizes past
  the scope it names.
- None of this is **production-ready**. It is an experimental prototype.
- WEXP does **not** validate another specification as correct. Your semantics
  are not on trial.

**A new interop finding does not automatically change WEXP.** If your case looks
like it exposes new semantics, it stops for review and adjudication rather than
being guessed at or quietly adopted. Repetition does not ratify semantics.
Neither does commercial interest.

## If you wrote your own implementation

An implementation of the Core-02 appraisal procedure written by somebody else
can be run here on the public corpus. See
[Bring an implementation](BRING-AN-IMPLEMENTATION.md).

## Start

**→ [Start an interoperability check](https://github.com/WEXP-dev/interop-test-lab/issues/new?template=interop-check.yml)**

Reading is public; submitting the GitHub form requires a GitHub account. If you
would rather just ask a question first, open the same form and say so in the
last field. That is a fine way to use it.

---

*Technical details, including the experimental prototype this runs on, start at
[`README.md`](README.md). You do not need them to ask a question.*
