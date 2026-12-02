# Moving development off the laptop

This essay explains how engineering organizations move backend development off laptops onto Linux servers over SSH, and how the server's external network boundary governs coding agents and sensitive data.

## Reading

- [Essay](essay.md) (21 minute read): why peer organizations keep backend checkouts on Linux virtual machines, when local setups remain simpler, and how to design SSH access, network exits, data brokers, agent isolation and an initial pilot.
- [Appendix](appendix.md) (12 minute read): published machine sizes, egress channels, source and personal-data controls, threat comparisons, Google's end-to-end access path and evidence strength by claim.

## Sources and contributor notes

- [STYLE.md](STYLE.md): register, structure and evidence rules for this essay, extending the [book style guide](../STYLE.md).
- [Development history notes](research/history_deep_dive.md): debugging diaries, support threads, personal posts and talks on remote development workflows from 2005–2015.
- [Source code and personal data notes](research/data_loss_deep_dive.md): breach postmortems, regulatory decisions, deployed controls and open limits.
- Evidence ledgers covering [development servers](research/ledger_a_server.md), [access, data and agents](research/ledger_b_access_data_agents.md) and [failures, staffing and adoption](research/ledger_c_failures_staffing_transition.md), alongside the initial [scoping notes](research_notes/Remote%20development%20machines%20at%20scale/).
- [figures/](figures/): three SVG diagrams generated deterministically by running `node remote-dev/figures/build.mjs` from the repository root.
