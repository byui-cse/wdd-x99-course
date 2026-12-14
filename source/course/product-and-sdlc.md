---
title: Product Development and the SDLC
body-class: index-page
---

## Connecting the Product Development Lifecycle and the SDLC

By the end of this course, you have practiced many parts of the product development lifecycle: finding a problem, learning about customers and the market, exploring a solution, prototyping, building an MVP, testing it, launching, and reviewing what happened. The Software Development Lifecycle (SDLC) gives another view of that work. It helps a team plan, analyze needs, design, build, test, deploy, and maintain the software that supports a product.

These lifecycles overlap, but they answer different questions. Product development asks whether the team is solving a valuable problem for customers and the business, and what product to pursue next. The SDLC asks how to turn the chosen direction into reliable software and support it after release. Neither is a one-way checklist: feedback can send the team back to discovery, design, or implementation at any point.

Review the course pages on [the product development process](../module-01/product-development.html), [the SDLC and product mindset](../module-02/index.html#the-software-development-lifecycle--with-a-product-mindset), and [building, measuring, and learning](../module-03/index.html#software-development-lifecycle-with-a-modern-product-approach) as you work through the connections below.

## A short lesson on the SDLC

The Software Development Lifecycle describes the work of specifying, building, checking, releasing, and supporting a software system. It is easy to remember the big verbs—plan, design, code, test, deploy, maintain—but each one has concrete engineering work behind it. Teams may organize that work differently. In Agile, they repeat and overlap the activities in small increments instead of completing each phase once for the entire project.

Product discovery helps a team choose a problem worth solving. The SDLC focuses on turning that direction into software that meets defined needs and continues to work after release. Here is what that software work involves.

### 1. Define and analyze software requirements

The team identifies the people and systems that will use or interact with the software, then gathers and clarifies what they need. Requirements describe **what the system must do** (functional requirements) and **the conditions it must meet** (nonfunctional or quality requirements such as security, performance, accessibility, reliability, or usability). The team also records constraints, resolves conflicts, and decides how each requirement can be checked. A clear requirement is specific enough that a developer can build toward it and a tester can determine whether it is satisfied.

For example, “make sign-in easy” is a goal, not a testable requirement. The team needs to clarify what users must be able to do, what information the system must protect, and what will count as a successful sign-in. Requirements can be written in different forms—specifications, user stories with acceptance criteria, use cases, or other team records. The important part is that the team shares an understanding of the expected behavior and can trace it into design and tests.

### 2. Design the system

System design describes how the software will meet its requirements. The team decides on the system structure and components, how they communicate, what data they store, and how the user interface and external services fit together. The design should account for requirements such as performance, privacy, security, and accessibility, not only the visible screens. Diagrams, interface definitions, data models, and prototypes can help people review the design before implementation.

### 3. Implement the design

During implementation, developers turn the design and requirements into working code. They integrate components, manage source code changes, review code, and often write unit tests as they go. The goal is not simply to make something that runs: the implementation should meet the agreed requirements and fit the design. In an iterative process, the team implements a small, coherent part of the system, then integrates it with the rest.

### 4. Verify and validate the software

Testing checks quality at several levels. Unit tests check small pieces of code; integration tests check whether components work together; system tests check the complete application; acceptance tests check whether it meets the agreed requirements for its users. Teams also test qualities such as security, performance, and accessibility when they matter to the system.

Two useful questions guide this work: **Did we build the system according to its requirements?** That is verification. **Does the system solve the intended problem for its users?** That is validation. Passing one check does not guarantee the other. A system can match its written requirements and still fail to help users, or it can seem helpful while containing defects that make it unreliable.

### 5. Deploy the software

Deployment moves a tested version into the environment where it will be used. The team prepares the release, configures the environment, handles data or version changes, and confirms the software is operating as expected. Teams may release to a limited group first, monitor the result, and expand access when the release is stable. A prototype or class demonstration shows an idea; it does not cover all the work of deploying and operating production software.

### 6. Operate, maintain, and eventually retire it

After release, the team monitors the system, fixes defects, applies updates, and responds to changes in its environment or requirements. Maintenance can include correcting faults, improving performance, adapting to new platforms, and making carefully scoped enhancements. Teams need to test changes so a fix does not break something else. Eventually, software may be replaced or retired, and its data and access need to be handled responsibly.

These activities connect through evidence and records. A requirement should inform the design; the design guides implementation; and tests provide evidence that the implemented system meets its requirements. If a test fails, the team investigates whether the requirement was unclear, the design missed something, or the code has a defect. In Agile, that same cycle happens repeatedly as the team delivers increments and updates requirements and tests. For a concise overview, see [OpenStax’s SDLC chapter](https://openstax.org/books/foundations-information-systems/pages/4-1-systems-analysis-and-design-for-application-development) and [NASA’s software life cycle guidance](https://swehb.nasa.gov/spaces/7150/pages/16449735/SWE-019+-%2BSoftware+Life+Cycle).

## Mapping the lifecycles

| SDLC activity | The software work and its connection to this course |
| --- | --- |
| **Requirements** | Gather, analyze, document, and prioritize software needs so they can be checked. User research and problem statements helped identify needs. Backlog items and acceptance criteria can record expected behavior; a full requirements specification may not have been required. |
| **System design** | Define components, data, interfaces, architecture, and quality decisions that will satisfy requirements. User flows and prototypes explored the experience; technical design describes how the working software will be structured. |
| **Implementation** | Write, review, integrate, and manage code that follows the design and requirements. Building the MVP and later increments provided implementation practice. |
| **Verification and validation** | Test components and the full system against requirements, and check whether it works for its intended users. User testing and sprint feedback supported validation. Code-level, integration, and system tests provide additional verification. |
| **Deployment** | Prepare and release a tested version to its operating environment. A demo or presentation communicates the product, but does not by itself practice production release and operations. |
| **Operations and maintenance** | Monitor the running system, fix defects, update it, and eventually retire it. Post-launch review points toward ongoing improvement; a real service also needs monitoring, support, and maintenance. |

The course gives you experience with parts of this lifecycle, but a prototype, MVP, or final presentation does not automatically mean you completed every software engineering activity. Use the SDLC to name what your team did, what evidence it produced, and what production work would still be needed.

## Check your understanding

Answer these in your own words. Use examples from your team's product to show how the ideas apply.

1. **Explain the SDLC to someone who has never taken this course.** What are its main activities, what does each contribute to building software, and why might a team revisit activities instead of moving through them only once?

2. **How is the SDLC different from the product development lifecycle?** Describe the main question each lifecycle helps a team answer, then explain how they work together when a team decides what product problem to solve and builds software to address it.

3. **Choose one part of your product.** Trace it through the SDLC: what need or requirement shaped it, what design decision guided it, how was it implemented, and how could the team verify it works as intended? Where did customer feedback or business priorities influence those choices?

4. **Suppose the software passes its tests, but users still cannot accomplish the task the feature was meant to support.** Explain the difference between verification and validation in this situation. Which SDLC work might need to be revisited, and what product development learning could help the team decide what to change?

5. **Your team is working towards a deployed working version.** What would you need to evaluate or change before supporting many real users reliably? Consider capacity, performance, security, monitoring, backups, and ongoing support. What areas would you focus on to scale your product?

## Takeaway

Do not confuse “we completed our sprint tasks” with “we completed the SDLC” or “we solved the product problem.” A strong product team keeps connecting the evidence about customer needs to clear requirements, thoughtful design, reliable implementation, meaningful testing, responsible release, and ongoing improvement.
