# Where a new port could help

[Back to the survey](README.md) · [All comparisons](catalog.tsv)

These are proposed engineering experiments. The ordering favors a small first milestone, a testable reference and reusable components. No speedup is assumed.

## First three prototypes

Target | First milestone | Acceptance test | Main risk
---|---|---|---
[chromVAR](https://github.com/GreenleafLab/chromVAR) | Compute deviations from a sparse peak matrix with fixed background indices | Compare expected counts, raw deviations, bias correction and Z scores separately. Include zero-depth cells and repeated background peaks. | Generating new backgrounds can conceal differences in the scoring kernel.
[riboWaltz](https://github.com/LabTranslationalArchitectomics/riboWaltz) | Estimate offsets from transcript-aligned reads grouped by length | Match start-codon histograms, tie breaking, corrected offsets and per-read positions on both strands. | Coordinates and trimming conventions can shift an entire frame.
[TOBIAS](https://github.com/loosolab/TOBIAS) | Reproduce FootprintScores from an existing corrected track | Compare per-base values, missing intervals, window edges and chromosome boundaries. | Partitioning a chromosome can introduce artifacts at chunk edges.

**Start with chromVAR.** Freeze the same background indices in both implementations. Profile sparse multiplication and background aggregation separately. Extend to background sampling only after scoring agrees. Compare with existing accelerated approaches such as [scPrinter](https://github.com/buenrostrolab/scPrinter) before committing to a full rewrite.

## Further candidates

Target | Smallest useful unit | What would justify continuing?
---|---|---
[SoupX](https://github.com/constantAmateur/SoupX) | Correct counts with fixed contamination fractions and supplied clusters | Lower peak memory on sparse matrices while preserving group totals and rounding behavior.
[rMATS](https://github.com/Xinglab/rmats-turbo) | Count junction evidence for a fixed set of skipped exons | Exact agreement on event identities and integer counts. Compare novel-event discovery separately.
[SLAM-DUNK](https://github.com/t-neumann/slamdunk) | Count conversions from fixed alignments and a supplied mask | Match per-read and per-feature counts across strand, quality, clipping and overlapping mates.
[ChIPseeker](https://github.com/YuLab-SMU/ChIPseeker) | Annotate peaks against a pinned transcript table | Match signed distances, ties, category priority and missing annotations.

## Before starting a repository

1. Search GitHub, crates.io and upstream branches again using both tool and method names. Prefer contributing to an existing implementation when practical.
2. Record upstream version, license, data provenance, options and platform. Identify which outputs are deterministic.
3. Build tiny edge cases and at least one representative public dataset. Keep final validation inputs separate from development fixtures.
4. Compare discrete outputs exactly after documented normalization. Set numerical tolerances before evaluating floating-point differences. Report mismatches by cause.
5. Benchmark wall time, CPU time and peak memory under matched thread counts and input formats. Report setup costs and failed runs.
6. Publish a command-level compatibility table. Stop or narrow the scope when the reference is ambiguous or the prototype offers no measurable user benefit.
