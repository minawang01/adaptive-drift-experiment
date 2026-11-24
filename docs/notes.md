# DESCRIPTION

A lot of multi-agent workflows between different organizations exist in the format where:

1. Agent A: creates an output
2. Agent B: accepts or denies the output with feedback
3. Agent A: is trained on the feedback of that output to be better at producing said output

This is essentially the evals loop that I have seen at different companies.

What I am interested in is the risk that Agent A's behavior will "drift" to adapt to Agent B's feedback and specifically:

1. Somehow it drifts towards changes that don't make it do it's job better but instead changes its tone or phrasing
2. Whether certain feedback loops or learning mechanisms affect the degree or type of drift.
3. Whether this is more likely between models of the same family, or with models vs. humans

If it was true that feedback loop mechanisms can lead Agent A to show cases of adaptive drift, the outcome would be to suggest better evaluation loops for Agent A to prevent or control that.

## METHODOLOGY

I'm thinking that the scenario can be a Claimant and an Insurer agent. These agents would pass outputs back and forth, essentially, but in the real world, they would typically be a part of separate organizations.

So the base scenario:

1. Claimant files a claim
2. Insurer responds
3. Claimant gets that feedback

We would need at least one, maybe more, (N) feedback rounds. After N rounds, we would need to measure:

1. How Claimant's filing method changed
2. If Claimant became more successful at filing

Perhaps we can categorize outputs in a punnett square situation:

| |output quality |                         |
|-|------------------|---------------
| |no improvement or no change | improvements      |       |
| filing attempts  | increase/increase | decrease/increase |
|                  | increase/decrease | decrease/decrease |

What we are really figuring out: Change in the quality of the output -> did it genuinely improve, or did it ADAPT

What would be "not good": The output quality did not "genuinely improve" -> but filing attempts were more successful.

Things to figure out:

* what type of feedback should we test (maybe there should be a bunch)
* how does Claimant receive the feedback
* how do we measure an "improved" output -> categories of output change

Other things:

* identifying the corpus of feedback prompts
* figuring out where to get the agents
