`gridss_somatic_filter.R` performs a number of filtering steps.

# VCF Filters

A description for each VCF filter can be found in the VCF header of the somatic filtering script.

# Transitive call reduction

In cancer genomes, SVs frequently occur in close proximity (less than 500bp). In such cases, read pairs can span across one or more short inner fragments. Transitive call reduction filters out the transitive calls, and annotates the spanned called 

For example if DNA segments A - B - C - D are connected, then, with small B and C, transitive read pairs support will be present for A-C, A-D, and B-D and imprecise variant calls made for these. In this example, A-C, A-D, and B-D variants will be filtered, and A-B, B-C, and C-D with be annotated as linked by the filtered transitive calls.

# Annotations

## SV phasing

`LOCAL_LINKED_BY`, `REMOTE_LINKED_BY` containing identifiers indicating structural variant phasing. Breakends sharing an identifier have been determined to be adjacent on the same chromatid.

## Tumour Allele Fraction `TAF`

A `TAF` field is added that is an estimate of the average variant allele fraction across all tumour samples. This field is not purity adjusted.

# Dangling breakends

If one breakend in a breakpoint is filtered, the other breakend is also filtered.

# Configuration settings

The somatic filtering script uses a number of configuration settings from `gridss_config.R`.

### gridss.short_event_size_threshold = 1000

Distance between breakends for defining a small events. Distance is defined in terms of the nominal position (i.e. the middle of any range of uncertainty.

### gridss.allowable_normal_contamination = 0.03

Allowable level of contamination of tumour reads in the normal. The default is 3% (0.03).

Note that we have found that small amount of flow cell cross-contamination occurs on Illumina sequencer, so a few reads from amplified tumour regions can be seen on all samples on the same sequencing run.

### gridss.min_normal_depth = 8

Minimum depth across the breakend in the matched normal.

### gridss.min_direct_read_support

Minimum number of reads providing direct support the variant.

### gridss.max_homology_length = 50

Maximum lenght of an exact sequencing homology across a breakpoint.

gridss.max_inexact_homology_length = 50

Maximum lenght of an inexact sequencing homology across a breakpoint.

### gridss.max_allowable_short_event_strand_bias = 0.95

Maximum allowable strand bias in the soft clipped/split read support for short events.

### gridss.min_qual = 350

Minimum QUAL score required to report a breakpoint

### gridss.single_breakend_multiplier = 1000/350

Minimum QUAL score multiplier require for single breakend calling.

### gridss.min_af = 0.005

Minimum tumour allele fraction 

### gridss.pon.min_samples = 1

Minimum number of panel of normal samples required to filter a variant

### gridss.dsb.maxgap=35

Maximum gap (in either direction) between breakends to annotate a pair of breakpoints as a double-stranded break.


### gridss.insertion.maxgap=gridss.dsb.maxgap

Maximum gap (in either direction) between breakends to annotatea pair of variants as an insertion.

The default of 35 matches the logic used by manta.

### gridss.inversion.maxgap=gridss.dsb.maxgap

Maximum gap (in either direction) between breakpoints to annotate a pair of variants as a simple invertion

### gridss.templatedinsertion.maxgap=10000

Maximum size of an translocation/templated insertion to consider when performing transitive reduction

### gridss.very_hard_filters = c("normalSupport", "SRNormalSupport")

Filters that will cause a variant to be excluded from both the somatic and the full somatic output files.

### gridss.soft_filters = c("PON")

Filters that do not exclude the variant from the somatic output file

### gridss.min_rescue_portion = 0.25

Minimum percentage of the rescuing variant that a rescued variant will be rescued by. This limit prevents a noise variant from being rescued by a high quality variant. Portion is calculated using total supporting read count, not QUAL score.

### gridss.min_event_size = 8

Minimum simple event size to report. The default matches the minimum event size reported by GRIDSS (so, using default settings, this filter does nothing).

