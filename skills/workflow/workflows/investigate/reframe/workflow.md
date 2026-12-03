# Reframe a project description

Use `$workflow reframe` when the user wants to know what practitioners call the thing they are building. Start with their original description and the relevant parts of their files or code. If all you have is a secondhand summary, ask for the original description or an example. Return the rewrite in chat; do not edit files or implement it.

If the same description fits several problems, name the two or three likeliest interpretations. Give each a distinguishing term and an observable sign. Say which sign in the user's material favors your reading, or ask the question that would distinguish them if the evidence is tied.

1. Rank useful terms by what they would change about the design. Aim for 8–12, without padding. For each, give a plain one-sentence definition, point to the phrase or behavior it names, and show one concrete request the term lets the user make. Link a real project, paper, or system that uses it in that sense. Open each source and check its usage; omit citations you cannot confirm. If verification is unavailable, say so rather than presenting examples as verified.
2. Compare two or three neighboring fields that address the same problem. For each, name the idea and terms worth borrowing and where the analogy stops working.
3. Identify an overlooked constraint, failure mode, or question that matters for this project. Keep it distinct from requirements the user actually gave.
4. Finish with a rewritten description in the user's voice. Keep their goal and constraints; use the new terms where they make the description more precise.
