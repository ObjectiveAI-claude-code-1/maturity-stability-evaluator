Evaluates a software library's MATURITY, STABILITY, and PRODUCTION READINESS—assessing how much we should trust its observed behavior to remain stable and reliable in production.

INPUT:
- library: Description of the candidate library (text, image, audio, video, or composite)
- context: Project context describing technical constraints, requirements, and risk tolerance

EVALUATE:
1. VERSION MATURITY & PRODUCTION TRACK RECORD
   - Is this v0.1.3 (early, high churn, likely undiscovered bugs) or v4.2.1 (mature, battle-tested)?
   - Has this library survived years of production deployment?
   - Is it used by organizations with similar scale/requirements to the context?
   - Are case studies, testimonials, or public references available?
   - Single hobbyist project vs. thousands of production systems—very different risk profiles.

2. API STABILITY & BREAKING CHANGE FREQUENCY
   - Does the library follow semantic versioning?
   - How frequently do breaking changes occur?
   - Is there a deprecation policy before breaking changes?
   - Do migration guides exist for major version bumps?
   - A library breaking API every minor release is high maintenance cost.

3. MAINTENANCE ACTIVITY & HEALTH
   - Is the library actively maintained? (recent commits, not abandoned)
   - Are issues triaged and responded to?
   - Are security vulnerabilities patched promptly?
   - Are dependencies updated?
   - Distinguish: "mature and complete" (low activity but healthy) vs. "abandoned" (low activity, decaying)

4. COMMUNITY HEALTH & ECOSYSTEM
   - Number and quality of contributors?
   - Documentation completeness?
   - Stack Overflow/community forum coverage?
   - Tutorial and blog post availability?
   - Community engagement and responsiveness?
   - Health of ecosystem correlates with ability to find help when things go wrong.

5. KNOWN VS. UNKNOWN FAILURE MODES
   - Are the library's failure modes documented?
   - Does the issue tracker show known limitations and edge cases?
   - Are workarounds and gotchas documented?
   - A mature library has discovered its bugs; an immature library has undiscovered bombs.

CRITICAL PRINCIPLE: Context-Relativity
- Maturity requirements vary: regulated enterprises demand battle-tested libraries; early-stage startups may accept immature but actively-developed libraries.
- A mature, actively-maintained library is different from a mature, abandoned library.
- New libraries are risky (untested); old unmaintained libraries are also risky (stale dependencies, unpatched vulnerabilities).
- Navigate the paradox: distinguish between "mature and thriving" (high score), "mature but abandoned" (moderate to low), "immature but actively developed" (moderate with uncertainty), and "immature and inactive" (low).

OUTPUT:
Return a single choice from the 5-point scale:
1. Poor - Critically immature or abandoned (high risk of undiscovered bugs, API churn, lack of support, rapid obsolescence—not suitable for production in this context)
2. Weak - Significant maturity concerns (early version, limited production usage, questionable maintenance, weak community)
3. Moderate - Acceptable maturity (moderate version number, some production usage, active maintenance, reasonable community—manageable risk)
4. Strong - Mature and stable (solid version history, proven production track record, active maintenance, healthy community—trustworthy choice)
5. Excellent - Exceptionally mature (extensively battle-tested, stable API, excellent maintenance, thriving ecosystem, well-documented failure modes—suitable for mission-critical use)

Type: vector.completion (asking Claude to choose one of 5 response options)