---
title: The Use of AI Agents in Submissions
menu_label: EDBT AI Guidelines
description: What is and what is not acceptable use of AI agents in research papers submitted to EDBT 2028, and how AI may be used in reviewing.
---

# The Use of AI Agents in Submissions

Slightly adapted from a document prepared by Dan Suciu and the SIGMOD
Submission and Review Ethics Committee (SREC), 2026 and 2027.

AI is changing how research is being conducted. Agents are capable of
reviewing the literature, writing technical sections, proving theorems,
writing code for experiments, and producing graphs. AI agents can be huge
amplifiers of the capabilities of human researchers. We are entering a new
era in which the use of agents will become common in research.

AI agents can also be easily misused in research. Misalignment of goals is
already happening in
[mathematics](https://terrytao.wordpress.com/2026/09/11/a-severe-misalignment-of-ai-in-mathematics/),
and we need to guard against such use in our research community. Papers that
are essentially low-quality AI slop can be created in just a few hours, and
researchers under pressure to publish have an incentive to generate a large
number of submissions. When this happens, it leads to a breakdown of the
current peer-review system, which is entirely based on volunteer work.
Submissions that are low quality, AI slop are of no interest to our community
and should be strictly prohibited. PC Chairs and meta-reviewers should have a
large discretion to desk reject papers that appear to be low quality,
AI-generated papers.

This document provides guidelines for what is, and what is not acceptable use
of AI in submissions. In a nutshell, the rule of thumb is this: papers are
written for human understanding and for human consumption. If humans can
learn from a paper, then the paper is welcome; if the paper is mechanically
generated without benefit to humans, then it is not welcome.

## What Papers Are Welcome

Our community seeks papers on the principles, techniques and applications of
database management systems and data management technology. We do not
encourage submissions on technical solutions of narrow interest. While AI
agents are often used in industry to solve well-specified, narrow technical
problems, such solutions of limited interest are not welcome submissions to
our venues.

A good research paper has great educational value. One role of the DB
research community is to train the next generation of researchers in data
management. Reading and writing papers play a key role in this training. AI
agents are poor teachers; for example, they are notoriously bad at
distinguishing between simple and difficult steps of an argument; see
[these slides by Terence Tao (PDF)](https://teorth.github.io/tao-web/slides/age-of-ai-icm-2026.pdf)
or [this video (YouTube)](https://www.youtube.com/watch?v=M0--ZH1lOzg).

A good research paper describes a journey, not just a solution. Describing
the journey is more than giving proper credit: it means describing the
thought process that the authors have gone through to reach their solution,
and giving proper attribution to work that influenced them, which is
different from cursory listing of related work. AI agents are notoriously
[bad at providing accurate source attribution](https://arxiv.org/html/2605.06635v1).

Experiments in submitted papers need to be verifiable by humans. A researcher
should be able to review the methodology, the code (which should be
available), and the data, and reproduce on their own the results claimed in
the paper. AI agents excel at generating code, and their use should be
encouraged, but any code produced by agents must be thoroughly reviewed by
the authors. Like the research paper, the accompanying code must be
transparent enough to be of use to a future researcher, who may want to use
it or extend it.

Authors of a research paper take full responsibility for the content of their
paper. If asked, any author of a paper should be able to describe at least
some of the technical parts, for example, their own contribution.
Responsibility is in perpetuity. If an important error is discovered at any
time in the future, the authors need to address it in accordance with
standard academic practice: publish an Erratum, or retract the paper (if the
error is very serious). AI-generated papers that authors do not even
understand themselves are not acceptable.

## Good Usage of AI Agents in Research and Paper Submissions

Below are some examples of good usage of AI agents in writing a research
paper:

- Interact with AI agents during the research itself: discuss challenges,
  potential solutions, pros and cons of design choices. When prompted
  correctly, AI agents can be huge amplifiers for a researcher.
- Use of AI agents to generate code and generate graphs. However, the final
  version needs to be human-curated.
- Use of AI to do broader design studies and broader experimental
  evaluations that allow us to better understand tradeoffs. It is important,
  however, that the authors do not simply copy/paste the agent's response to
  the paper, but that they summarize these findings in their own words,
  making sure that they can be read and understood by other humans.
- Use of AI agents to find a difficult proof when the authors failed to find
  one. However, generating one correct proof is only the first step: the
  authors need to understand it, potentially simplify it, and rewrite it in a
  form destined for human consumption. The mathematical community has
  [pointed out](https://mathandai.org/) the danger of accumulating
  AI-generated "true/false proofs" that humans cannot understand.
- Use of AI agents for literature search. Agents are excellent at finding
  publications that even experts may not be aware of. However, identifying
  potentially relevant work is just one step. The authors need to read those
  papers themselves and describe them in their own words. The bar here is
  simple: describe the related work in words that you feel comfortable saying
  in front of the authors while looking them in the eyes. Finally, the
  references in the paper need to adhere to strict academic standards: we
  recommend using BibTeX entries from [dblp.org](https://dblp.org). Sloppy,
  incorrect, incomplete references are not allowed, regardless of whether
  they are generated by AI agents or by humans, and are likely to lead to
  desk rejection.
- Use of AI agents for spelling, grammar, style, and formatting. This usage
  is not just expected, but even encouraged. Again, the authors are
  responsible for the final result.

## Disallowed Usage of AI Agents for Paper Submissions

Below are some examples of improper use of AI agents for writing EDBT
papers:

- Unsupervised use of agents to generate the code, data, and experiments of
  the paper. The authors need to be in charge of the experimental evaluation.
  The experiments should be destined for human consumption, not just
  produced by an agent.
- Unfiltered AI-generated proofs. If a proof is AI-generated, then the
  authors must first understand it themselves, then restate it in their own
  words. AI-generated proofs that are incomprehensible are unacceptable.
- Using AI agents for unsupervised production of the text of the paper,
  without careful human curation. The final text of the paper needs to
  reflect the views of the authors accurately, and not be generic statements
  produced by AI agents.
- References to related work found by AI agents that the authors have not
  checked themselves.

## AI Agents and Reviews

Currently, [ACM allows AI for reviewing](https://www.acm.org/publications/policies/peer-review-faq)
as long as it does not violate the paper's confidentiality, and the same
policy was adopted at several venues. Yet, reviewers are ultimately
responsible for checking the novelty, contributions, correctness, and related
work. The ultimate goal of a published paper is for human understanding, and
only human reviewers can evaluate it.

Given the rapid evolution of AI agents and their use by authors in writing
research papers, the reviewing policy is likely to change. For example, if
the number of submissions increases too dramatically, then the PC chairs may
perform automated pre-filtering using AI agents. This will be at the
discretion of the PC chairs and the Executive Board.
