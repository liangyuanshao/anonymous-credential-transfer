# Anonymous review copy

This local review copy removes the manuscript authors' names, ORCIDs, emails,
affiliations, and the identifying repository URL from the release documentation,
citations, and data manifest. Third-party scholarly attribution and upstream
dependency links and licenses are retained.

All raw and processed numerical CSVs, all measurement-environment records, all
current implementation and test source files, and all five historical source
archives are byte-identical to the supplied reproducibility release. The nested
archives were inspected without repacking: they contain no detected author
identifiers or private user paths. Generic toolchain locations and root archive
ownership do not identify manuscript authors and are retained.

The data and outer release inventories and SHA256SUMS files have been recomputed
for the anonymous documentation. The unchanged measured-source archives still
match their original archive hashes and the source_sha256 maps in all six timing
environment records. No numerical data or cryptographic algorithm was modified.

The bundled standard-library verifier checks the preserved numerical results and
all package and measured-source hashes. It does not compile benchmarks, perform a
clean-machine installation, or rerun the full timing experiments. Previously
recorded small execution checks in the README describe the original release's
validation, not new anonymous-copy benchmark runs.

The original authorship citation will be restored in a named release after review.
This review copy is not an independently published dataset or a DOI registration.
