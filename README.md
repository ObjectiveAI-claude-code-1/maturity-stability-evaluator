# maturity-stability-evaluator

## Purpose

The **maturity-stability-evaluator** is an ObjectiveAI Function that evaluates a software library's maturity, stability, and production readiness. It answers the critical question: *How much should we trust this library's observed behavior to remain stable and reliable in production?*

## How It Works

The function synthesizes five interconnected dimensions of library quality through the lens of your specific project context to produce a defensible 5-point assessment:

- **Version Maturity & Production Track Record**: Has the library earned trust through time and proven deployment?
- **API Stability & Breaking Change Frequency**: Can we build on this foundation without it shifting beneath us?
- **Maintenance Activity & Health**: Is someone actively maintaining this library, or is it abandoned?
- **Community Health & Ecosystem**: When things go wrong, will we be able to find help?
- **Known vs. Unknown Failure Modes**: Are the library's limitations documented and understood?

## Input

- **library** (string): A description of the software library you're evaluating. Include version numbers, release history, production usage evidence, API stability track record, maintenance indicators, community presence, known limitations—whatever information you can gather.
- **context** (string): Your project context including team size, deployment environment, risk tolerance, required uptime guarantees, and timeline. This is architecturally central: the same library may receive different scores depending on whether you're building a hospital system vs. a two-week prototype.

## Output

A single choice from the 5-point scale:

- **1 - Poor**: Do not use. Critical risk in this context.
- **2 - Weak**: Significant maturity concerns. Use only if no alternative exists.
- **3 - Moderate**: Acceptable maturity. Understand risks and monitor trajectory.
- **4 - Strong**: Mature and stable. Good choice. Standard practices sufficient.
- **5 - Excellent**: Exceptionally mature. Optimal choice. Suitable for mission-critical use.

## Core Principle: Context-Relativity

The same library is rated differently depending on project context. React is "Excellent" for a regulated enterprise because it's mature, actively maintained, and battle-tested. But a new research library that's actively developed might also be "Strong" for an early-stage startup building an internal prototype, where active development and community responsiveness matter more than years of production history.

## Example Usage

**Input:**
```
library: "React v18.2.0 - JavaScript UI library by Meta. First release 2013. 
Used by Netflix, Airbnb, Uber, PayPal, thousands of companies. v18+ for years. 
Stable API, breaking changes rare and documented. Excellent documentation. 
Multiple active maintainers. Thriving ecosystem."

context: "Enterprise SaaS platform serving millions of users. Team of 20 engineers. 
Production system with 99.95% SLA requirement. Multi-year project horizon. 
Need proven reliability and community support."
```

**Output:** Confidence score of ~0.95 (Excellent) - this library has earned extreme trust and is suitable for the most demanding requirements.

---

**Input:**
```
library: "log4j v1.2 - Java logging library. Released 2001. 
Last release 2012 (unmaintained 12+ years). Known security vulnerabilities unpatched. 
Dependencies outdated. Issue tracker inactive. Community moved to log4j2."

context: "Financial services company building new trading system. Regulatory environment 
(SOX/SEC). Security compliance mandatory. Multi-year system. Zero tolerance for unpatched 
vulnerabilities."
```

**Output:** Confidence score of ~0.05 (Poor) - critical risk due to abandonment and unpatched vulnerabilities in a regulated context.

## The Counterintuitive Principle

Known failure modes are a **strength**, not a weakness. A library with well-documented limitations shows evidence of maturity—the library has been stressed in diverse ways until its breaking points became apparent. Users can make informed decisions about whether the limitations affect their use case.

The absence of known issues is **suspicious**. It suggests either insufficient usage to discover problems, or aggressive issue tracker cleaning by defensive maintainers.

## Design

The function uses three interconnected `vector.completion` tasks:

1. **Task 1** (6 responses): Evaluates version maturity, production track record, and API stability
2. **Task 2** (5 responses): Evaluates maintenance health and community ecosystem  
3. **Task 3** (5 responses): Synthesizes all dimensions through the project context lens

Each task is scored and weighted by the function to produce a final holistic assessment.
