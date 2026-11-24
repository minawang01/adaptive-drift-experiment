### DESCRIPTION
A lot of multi-agent workflows between different organizations exist in the format where:
1. Agent A: creates an output
2. Agent B: accepts or denies the output with feedback
3. Agent A: is trained on the feedback of that output to be better at producing said output

This is essentially the evals loop that I have seen at different companies.

What I am interested in is the risk that Agent A's behavior will "drift" to adapt to Agent B's feedback and specifically:
1. Somehow it drifts towards changes that don't make it do it's job better but instead changes its tone or phrasing
2.  Whether certain feedback loops or learning mechanisms affect the degree or type of drift.
3. Whether this is more likely between models of the same family, or with models vs. humans

If it was true that feedback loop mechanisms can lead Agent A to show cases of adaptive drift, the outcome would be to suggest better evaluation loops for Agent A to prevent or control that.