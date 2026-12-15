---
date: '2026-12-16T09:48:14+11:00'
title: 'A Workflow for Small Research Projects with ChatGPT'
---

I've been having good success using ChatGPT (GPT-6.2) to investigate small research questions and develop the results into technical reports or short monographs.

The approach is essentially a structured, iterative research workflow in which the LLM assists with planning, investigation, synthesis, writing, and critical review, while I maintain control over the project, its direction, and its artifacts.

The following is a generalised description of the workflow that can serve as a starting point for future research projects.

(_YES, we wrote this together based on my notes to-date_)

## 1. Project Formulation

The project begins with a relatively messy exploratory phase.

This involves discussing the background, context, inspiration, existing knowledge, and motivation for the investigation. The objective is to determine what kind of research project is being undertaken.

For example:

- **Descriptive:** Document and characterise a subject or phenomenon.
- **Historical:** Reconstruct the origins, development, or evolution of an idea.
- **Explanatory:** Investigate why or how something works.
- **Synthetic:** Consolidate and reconcile knowledge from disparate sources.
- **Empirical:** Investigate a question through data analysis or computational experiments.
- **Contribution:** Develop a new method, model, taxonomy, framework, or theoretical insight.

The outcome of this phase is a clearly defined research question, scope, objectives, non-objectives, and intended contribution.

This becomes the seed from which the remainder of the project grows.

## 2. Project Documentation

The project is governed by a small collection of plain-text documents maintained in a local repository.

| Document | Purpose |
|---|---|
| `scope.txt` | Research question, motivation, scope, objectives, and intended contribution. |
| `instructions.txt` | General instructions governing how work on the project is undertaken. |
| `style.txt` | Conventions for prose, terminology, mathematics, citations, tables, figures, and SVG illustrations. |
| `plan.txt` | Detailed research plan, tasks, dependencies, deliverables, reviews, and decision gates. |
| `prompts.txt` | Common prompt preamble and task-specific prompts for executing the plan. |
| `status.txt` | Current project state, completed work, outstanding issues, blockers, decisions, and next steps. |

These documents effectively externalise the working memory and operating procedures of the research project.

They are living documents, not static specifications. They are reviewed and revised throughout the investigation as new information becomes available.

## 3. Research Planning

A detailed plan is developed that describes the progression from the initial research question to a finished publication.

Depending on the nature of the project, this might involve literature discovery, literature review, historical investigation, conceptual analysis, mathematical formalisation, computational experiments, synthesis, manuscript preparation, and final review.

The plan decomposes the investigation into relatively small, discrete tasks, each with explicit inputs, objectives, and expected outputs.

Importantly, the plan includes both red-teaming tasks and decision gates. It is not simply a linear sequence of writing assignments.

The plan is itself reviewed and challenged before execution begins.

## 4. Task Execution

Each task is undertaken in a new ChatGPT conversation within a dedicated ChatGPT Project with project-specific memory.

The complete current project repository is packaged into a ZIP archive and supplied as context for each task, along with the appropriate prompt and any additional resources, such as research papers obtained for the literature review.

The general execution cycle is:

1. Package the current project.
2. Start a new conversation.
3. Provide the project archive and task prompt.
4. Provide any required primary source material.
5. Execute the task.
6. Review the resulting artifacts.
7. Incorporate accepted changes into the local repository.
8. Update the project plan and status as required.

The local repository is always the canonical source of truth, not the contents of a conversation or the memory maintained by ChatGPT.

Each conversation is effectively a relatively independent research session operating on an explicit snapshot of the project.

### Piecewise Changes

Changes to existing work products, particularly the manuscript, are preferably presented as a series of discrete, actionable edits rather than wholesale replacements of files.

Each proposed change specifies:

- The file to be modified.
- The location of the change, with sufficient surrounding context to locate it unambiguously.
- The operation to perform: add, delete, or replace.
- The exact text to add, remove, or substitute.
- The rationale for the change, where it is not obvious.

I review and apply these changes manually, one at a time.

Although this introduces some friction into the process, it is deliberate. It provides an opportunity to read, understand, and think through each change, consider its implications, and accept, reject, or modify it.

This keeps me intimately familiar with the evolving work product and prevents substantive changes from being introduced unnoticed.

## 5. Literature and Evidence

Literature discovery and literature analysis are treated as distinct activities where appropriate.

ChatGPT can identify relevant literature and specify what primary sources are required. I obtain the papers and provide them directly as PDF files for detailed investigation.

Claims, interpretations, and conclusions should be grounded in the available source material. References and citations are checked against the original documents, rather than relying on the model's recollection of the literature.

Where appropriate, computational experiments are used to investigate questions, test hypotheses, reproduce published results, or support theoretical arguments.

The source material, experimental code, results, and intermediate analyses are retained as project artifacts.

## 6. Red Teaming and Decision Gates

Red teaming is an integral part of the research process and is performed regularly throughout the project, rather than only at the end.

A separate task might critically review the literature synthesis, challenge an argument, verify citations, inspect experimental methodology, or look for unsupported conclusions.

These reviews frequently uncover problems, including typographical errors, transcription errors, copy-and-paste mistakes, inconsistencies, incorrect interpretations, methodological weaknesses, and gaps in the investigation.

Sometimes a review reveals that a task was too ambitious and needs to be decomposed into several smaller investigations.

Decision gates serve a different purpose. They evaluate the state and viability of the project at important milestones.

Typical questions at a gate include:

- Is the investigation systematic and sufficiently rigorous?
- Are the findings supported by the evidence?
- Are there important gaps in the investigation?
- Is the proposed contribution still defensible?
- Is further investigation or experimentation required?
- Should the project continue, change direction, narrow its scope, or terminate?

Red teaming improves the quality of the work. Decision gates determine whether the work is worth continuing.

## 7. Incremental Publication

The work product is developed incrementally as Markdown files within a Hugo book project.

This allows me to render and read the emerging manuscript locally throughout the investigation, rather than waiting until the research is complete to review a large generated document.

The manuscript, tables, equations, SVG figures, references, and supporting artifacts develop alongside the investigation.

Writing is therefore not exclusively a final phase of the project. It is also a mechanism for organising knowledge, exposing gaps, clarifying arguments, and identifying further research questions.

### Human Reading and Review

The project plan also includes explicit tasks for me to read individual chapters, groups of chapters, or the entire manuscript from beginning to end.

During these reading sessions, I develop my own notes, questions, criticisms, and suggestions for improvement. These might concern the research itself, the presentation of an argument, the clarity of an explanation, the ordering of material, or the overall coherence of the manuscript.

These notes become the basis for a subsequent task in which ChatGPT helps investigate and address the feedback, proposing piecewise changes to the work product.

This is distinct from LLM-based red teaming. It allows me to engage with the work as a reader, reflect on what has been learned, form my own conclusions, and identify directions that might not have emerged through automated review.

The plan therefore includes tasks for both the researcher and the LLM.

## 8. Project Infrastructure

A simple Makefile provides repeatable operations for managing the project, such as:

- Creating a ZIP archive for the next research session.
- Starting the local Hugo development server.
- Running computational experiments.
- Executing unit tests and validation checks.
- Regenerating tables, results, and programmatically generated SVG figures.
- Building the finished publication.

Where practical, derived artifacts are reproducible from source code and data retained within the repository.

The project should be understandable, reproducible, and resumable without access to the original ChatGPT conversations.

## 9. Adaptive Project Management

The research plan is not a waterfall development process.

New findings, critical reviews, human feedback, and unexpected results may require revisiting earlier work, obtaining additional literature, reformulating questions, introducing experiments, or abandoning an unproductive line of investigation.

The scope, plan, prompts, and status documents are updated accordingly.

The objective is not to faithfully execute the original plan. The objective is to undertake a defensible investigation and produce a high-quality research artifact.

## Summary

The central idea is to treat LLM-assisted research as a disciplined, artifact-driven, iterative process rather than an extended conversation or a single large generation task.

The approach combines established practices from scientific research, software engineering, technical writing, and project management:

- Explicit research questions and scope.
- Externalised project memory.
- Task decomposition and context management.
- Evidence-based investigation.
- Reproducible computational work.
- Independent critical review.
- Explicit decision gates.
- Incremental manuscript development.
- Piecewise, human-approved changes.
- Dedicated human reading and feedback cycles.
- Adaptive planning.

The LLM provides much of the capacity for investigation, synthesis, implementation, and writing. The researcher provides direction, judgement, oversight, verification, and acceptance of the work.

Importantly, the researcher remains an active participant in the intellectual process, not merely an operator overseeing the production of a document. The workflow is designed to facilitate learning and discovery as much as it is designed to produce a finished publication.

The result is a repeatable framework for undertaking small, focused research projects that culminate in substantive, standalone publications.