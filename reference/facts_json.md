# Facts as JSON

Writes facts as JSON, either as nested values
(`{"cpu": {"effective": 2}}`) or, with `metadata = TRUE`, as one object
per fact with its status and source. Requires the jsonlite package.

## Usage

``` r
facts_json(x = facts(), namespaces = NULL, pretty = FALSE, metadata = FALSE)
```

## Arguments

- x:

  A `zufax` object from
  [`facts()`](https://pedrobtz.github.io/zufax/reference/facts.md).

- namespaces:

  Namespaces to include. With `NULL`, all default namespaces plus any
  opt-in namespace already resolved in `x`.

- pretty:

  Indent the output.

- metadata:

  Include `status`, `source`, `resolver`, `elapsed` and `message` for
  every fact.

## Value

A JSON string of class `json`.

## Details

Unlimited values (`Inf`) are written as the string `"Inf"` and unknown
values (`NA`) as `null`. Times are ISO 8601 in UTC, named vectors become
objects and data frames become arrays of objects. Vectors of length one
are written as scalars.

## See also

[`facts_df()`](https://pedrobtz.github.io/zufax/reference/facts_df.md)
for the same information as a data frame.

## Examples

``` r
facts_json(namespaces = "cpu", pretty = TRUE)
#> {
#>   "cpu": {
#>     "model": "Intel(R) Xeon(R) 6975P-C",
#>     "vendor": "Intel",
#>     "flags": ["fpu", "vme", "de", "pse", "tsc", "msr", "pae", "mce", "cx8", "apic", "sep", "mtrr", "pge", "mca", "cmov", "pat", "pse36", "clflush", "mmx", "fxsr", "sse", "sse2", "ss", "ht", "syscall", "nx", "pdpe1gb", "rdtscp", "lm", "constant_tsc", "arch_perfmon", "rep_good", "nopl", "xtopology", "nonstop_tsc", "cpuid", "aperfmperf", "tsc_known_freq", "pni", "pclmulqdq", "monitor", "vmx", "ssse3", "fma", "cx16", "pdcm", "pcid", "sse4_1", "sse4_2", "x2apic", "movbe", "popcnt", "tsc_deadline_timer", "aes", "xsave", "avx", "f16c", "rdrand", "hypervisor", "lahf_lm", "abm", "3dnowprefetch", "cpuid_fault", "ssbd", "ibrs", "ibpb", "stibp", "ibrs_enhanced", "tpr_shadow", "flexpriority", "ept", "vpid", "ept_ad", "fsgsbase", "tsc_adjust", "bmi1", "avx2", "smep", "bmi2", "erms", "invpcid", "avx512f", "avx512dq", "rdseed", "adx", "smap", "avx512ifma", "clflushopt", "clwb", "avx512cd", "sha_ni", "avx512bw", "avx512vl", "xsaveopt", "xsavec", "xgetbv1", "xsaves", "avx_vnni", "avx512_bf16", "wbnoinvd", "ida", "arat", "vnmi", "avx512vbmi", "umip", "pku", "ospke", "waitpkg", "avx512_vbmi2", "gfni", "vaes", "vpclmulqdq", "avx512_vnni", "avx512_bitalg", "tme", "avx512_vpopcntdq", "rdpid", "bus_lock_detect", "cldemote", "movdiri", "movdir64b", "md_clear", "serialize", "amx_bf16", "avx512_fp16", "amx_tile", "amx_int8", "flush_l1d", "arch_capabilities"],
#>     "isa_level": "x86-64-v4",
#>     "host": {
#>       "logical": 4,
#>       "physical": 2,
#>       "sockets": 1
#>     },
#>     "affinity": 4,
#>     "load": {
#>       "1min": 1.25,
#>       "5min": 0.56,
#>       "15min": 0.23
#>     },
#>     "cgroup": {
#>       "quota": "Inf",
#>       "cpuset": 4,
#>       "weight": 100,
#>       "pressure": {
#>         "some": 0.96,
#>         "full": 0
#>       }
#>     },
#>     "effective": 4,
#>     "effective_exact": 4
#>   }
#> } 
```
