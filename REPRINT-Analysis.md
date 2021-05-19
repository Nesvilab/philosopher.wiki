This tutorial describes how to analyze protein-protein interaction (AP-MS) data using `pipeline` for downstream analysis with [REPRINT](https://reprint-apms.org/). Here we use the built-in search engine Comet for peptide-spectrum matching, but [MSFragger](http://msfragger.nesvilab.org/) can be used instead.

We will need:

* Spectral files in mzML format
* [Philosopher](https://philosopher.nesvilab.org/) (version 2.1.2 or higher)

Please note: The commands shown below are formatted for Linux. For Windows, you will need to adjust folder separators from '/' to '\\'.


## Set up the workspace

Make a new folder and place the mzML files inside, along with the philosopher program and the pipeline configuration template file, `philosopher.yml`.
If you don't already have a protein FASTA database from Philosopher (e.g. \[download-date\]-decoys-reviewed-contam-UP000005640.fas), run the following two commands inside this new folder:

`philosopher workspace --init`

`philosopher database --id UP000005640 --reviewed --contam`

This will download a sequence database of reviewed proteins from UniProt and add common contaminants and decoys. To use an organism other than human, find the corresponding identifier by searching [proteomes](https://www.uniprot.org/proteomes/).

Place each of the mzML files inside a separate sub-folder with names as follows:

Negative controls: `CONTROL_1`, `CONTROL_2`, `CONTROL_3`, etc.

Bait IPs: `[GENE]_[replicate]`, where `[GENE]` is the official gene symbol of the protein, e.g. `HDAC5_1`. If there are multiple conditions for the same bait protein (e.g. mutant and wt), use `HDAC5_wt_1` and `HDAC5_mutant_1` format.

## Set up Comet parameters

Inside the workspace, make a `comet.params` file with the following. Make sure to specify the path to the FASTA sequence database.

```
# comet_version 2019.01 rev. 1
# Comet MS/MS search engine parameters file.
# Everything following the '#' symbol is treated as a comment.

database_name = /path/to/FASTA
decoy_search = 0                       # 0=no (default), 1=concatenated search, 2=separate search
peff_format = 0                        # 0=no (normal fasta, default), 1=PEFF PSI-MOD, 2=PEFF Unimod
peff_obo =                             # path to PSI Mod or Unimod OBO file

num_threads = 0                        # 0=poll CPU to set num threads; else specify num threads directly (max 128)

#
# masses
#
peptide_mass_tolerance = 20.00
peptide_mass_units = 2                 # 0=amu, 1=mmu, 2=ppm
mass_type_parent = 1                   # 0=average masses, 1=monoisotopic masses
mass_type_fragment = 1                 # 0=average masses, 1=monoisotopic masses
precursor_tolerance_type = 1           # 0=MH+ (default), 1=precursor m/z; only valid for amu/mmu tolerances
isotope_error = 3                      # 0=off, 1=0/1 (C13 error), 2=0/1/2, 3=0/1/2/3, 4=-8/-4/0/4/8 (for +4/+8 labeling)

#
# search enzyme
#
search_enzyme_number = 1               # choose from list at end of this params file
search_enzyme2_number = 0              # second enzyme; set to 0 if no second enzyme
num_enzyme_termini = 2                 # 1 (semi-digested), 2 (fully digested, default), 8 C-term unspecific , 9 N-term unspecific
allowed_missed_cleavage = 2            # maximum value is 5; for enzyme search

#
# Up to 9 variable modifications are supported
# format:  <mass> <residues> <0=variable/else binary> <max_mods_per_peptide> <term_distance> <n/c-term> <required> <neutral_loss>
#     e.g. 79.966331 STY 0 3 -1 0 0 97.976896
#
variable_mod01 = 15.9949 M 0 3 0 0 0 0.0
variable_mod02 = 42.010565 n 0 1 -1 0 0 0.0
variable_mod03 = 229.162932 n 0 1 -1 0 0 0.0
variable_mod04 = 229.162932 S 0 1 -1 0 0 0.0
variable_mod05 = 0.0 X 0 3 -1 0 0 0.0
variable_mod06 = 0.0 X 0 3 -1 0 0 0.0
variable_mod07 = 0.0 X 0 3 -1 0 0 0.0
variable_mod08 = 0.0 X 0 3 -1 0 0 0.0
variable_mod09 = 0.0 X 0 3 -1 0 0 0.0
max_variable_mods_in_peptide = 5
require_variable_mod = 0

#
# fragment ions
#
# ion trap ms/ms:  1.0005 tolerance, 0.4 offset (mono masses), theoretical_fragment_ions = 1
# high res ms/ms:    0.02 tolerance, 0.0 offset (mono masses), theoretical_fragment_ions = 0, spectrum_batch_size = 15000
#
fragment_bin_tol = 1.0005              # binning to use on fragment ions
fragment_bin_offset = 0.4              # offset position to start the binning (0.0 to 1.0)
theoretical_fragment_ions = 1          # 0=use flanking peaks, 1=M peak only
use_A_ions = 0
use_B_ions = 1
use_C_ions = 0
use_X_ions = 0
use_Y_ions = 1
use_Z_ions = 0
use_NL_ions = 0                        # 0=no, 1=yes to consider NH3/H2O neutral loss peaks

#
# output
#
output_sqtstream = 0                   # 0=no, 1=yes  write sqt to standard output
output_sqtfile = 0                     # 0=no, 1=yes  write sqt file
output_txtfile = 0                     # 0=no, 1=yes  write tab-delimited txt file
output_pepxmlfile = 1                  # 0=no, 1=yes  write pep.xml file
output_percolatorfile = 0              # 0=no, 1=yes  write Percolator tab-delimited input file
print_expect_score = 1                 # 0=no, 1=yes to replace Sp with expect in out & sqt
num_output_lines = 5                   # num peptide results to show
show_fragment_ions = 0                 # 0=no, 1=yes for out files only

sample_enzyme_number = 1               # Sample enzyme which is possibly different than the one applied to the search.
                                       # Used to calculate NTT & NMC in pepXML output (default=1 for trypsin).

#
# mzXML parameters
#
scan_range = 0 0                       # start and end scan range to search; either entry can be set independently
precursor_charge = 0 0                 # precursor charge range to analyze; does not override any existing charge; 0 as 1st entry ignores parameter
override_charge = 0                    # 0=no, 1=override precursor charge states, 2=ignore precursor charges outside precursor_charge range, 3=see online
ms_level = 2                           # MS level to analyze, valid are levels 2 (default) or 3
activation_method = ALL                # activation method; used if activation method set; allowed ALL, CID, ECD, ETD, ETD+SA, PQD, HCD, IRMPD

#
# misc parameters
#
digest_mass_range = 500.0 5000.0       # MH+ peptide mass range to analyze
peptide_length_range = 7 50            # minimum and maximum peptide length to analyze (default 1 63; max length 63)
num_results = 100                      # number of search hits to store internally
max_duplicate_proteins = 20            # maximum number of protein names to report for each peptide identification; -1 reports all duplicates
skip_researching = 1                   # for '.out' file output only, 0=search everything again (default), 1=don't search if .out exists
max_fragment_charge = 3                # set maximum fragment charge state to analyze (allowed max 5)
max_precursor_charge = 6               # set maximum precursor charge state to analyze (allowed max 9)
nucleotide_reading_frame = 0           # 0=proteinDB, 1-6, 7=forward three, 8=reverse three, 9=all six
clip_nterm_methionine = 0              # 0=leave sequences as-is; 1=also consider sequence w/o N-term methionine
spectrum_batch_size = 15000            # max. # of spectra to search at a time; 0 to search the entire scan range in one loop
decoy_prefix = rev_                  # decoy entries are denoted by this string which is pre-pended to each protein accession
equal_I_and_L = 1                      # 0=treat I and L as different; 1=treat I and L as same
output_suffix =                        # add a suffix to output base names i.e. suffix "-C" generates base-C.pep.xml from base.mzXML input
mass_offsets =                         # one or more mass offsets to search (values substracted from deconvoluted precursor mass)
precursor_NL_ions =                    # one or more precursor neutral loss masses, will be added to xcorr analysis

#
# spectral processing
#
minimum_peaks = 10                     # required minimum number of peaks in spectrum to search (default 10)
minimum_intensity = 0                  # minimum intensity value to read in
remove_precursor_peak = 0              # 0=no, 1=yes, 2=all charge reduced precursor peaks (for ETD), 3=phosphate neutral loss peaks
remove_precursor_tolerance = 1.5       # +- Da tolerance for precursor removal
clear_mz_range = 0.0 0.0               # for iTRAQ/TMT type data; will clear out all peaks in the specified m/z range

#
# additional modifications
#

add_Cterm_peptide = 0.0
add_Nterm_peptide = 0.0
add_Cterm_protein = 0.0
add_Nterm_protein = 0.0

add_G_glycine = 0.0000                 # added to G - avg.  57.0513, mono.  57.02146
add_A_alanine = 0.0000                 # added to A - avg.  71.0779, mono.  71.03711
add_S_serine = 0.0000                  # added to S - avg.  87.0773, mono.  87.03203
add_P_proline = 0.0000                 # added to P - avg.  97.1152, mono.  97.05276
add_V_valine = 0.0000                  # added to V - avg.  99.1311, mono.  99.06841
add_T_threonine = 0.0000               # added to T - avg. 101.1038, mono. 101.04768
add_C_cysteine = 57.021464             # added to C - avg. 103.1429, mono. 103.00918
add_L_leucine = 0.0000                 # added to L - avg. 113.1576, mono. 113.08406
add_I_isoleucine = 0.0000              # added to I - avg. 113.1576, mono. 113.08406
add_N_asparagine = 0.0000              # added to N - avg. 114.1026, mono. 114.04293
add_D_aspartic_acid = 0.0000           # added to D - avg. 115.0874, mono. 115.02694
add_Q_glutamine = 0.0000               # added to Q - avg. 128.1292, mono. 128.05858
add_K_lysine = 229.162932              # added to K - avg. 128.1723, mono. 128.09496
add_E_glutamic_acid = 0.0000           # added to E - avg. 129.1140, mono. 129.04259
add_M_methionine = 0.0000              # added to M - avg. 131.1961, mono. 131.04048
add_O_ornithine = 0.0000               # added to O - avg. 132.1610, mono  132.08988
add_H_histidine = 0.0000               # added to H - avg. 137.1393, mono. 137.05891
add_F_phenylalanine = 0.0000           # added to F - avg. 147.1739, mono. 147.06841
add_U_selenocysteine = 0.0000          # added to U - avg. 150.0379, mono. 150.95363
add_R_arginine = 0.0000                # added to R - avg. 156.1857, mono. 156.10111
add_Y_tyrosine = 0.0000                # added to Y - avg. 163.0633, mono. 163.06333
add_W_tryptophan = 0.0000              # added to W - avg. 186.0793, mono. 186.07931
add_B_user_amino_acid = 0.0000         # added to B - avg.   0.0000, mono.   0.00000
add_J_user_amino_acid = 0.0000         # added to J - avg.   0.0000, mono.   0.00000
add_X_user_amino_acid = 0.0000         # added to X - avg.   0.0000, mono.   0.00000
add_Z_user_amino_acid = 0.0000         # added to Z - avg.   0.0000, mono.   0.00000

#
# COMET_ENZYME_INFO _must_ be at the end of this parameters file
#
[COMET_ENZYME_INFO]
0.  No_enzyme              0      -           -
1.  Trypsin                1      KR          P
2.  Trypsin/P              1      KR          -
3.  Lys_C                  1      K           P
4.  Lys_N                  0      K           -
5.  Arg_C                  1      R           P
6.  Asp_N                  0      D           -
7.  CNBr                   1      M           -
8.  Glu_C                  1      DE          P
9.  PepsinA                1      FL          P
10. Chymotrypsin           1      FWYL        P
```

## Set up the Philosopher pipeline configuration file

We will do the analysis using the automated **pipeline** mode, which will automatically run all the necessary steps for us. The pipeline mode uses the _philosopher.yml_ configuration file. The configuration file is divided in two sections: the first part contains a list of all the commands the program is able to automate, and the following section contains the specific parameters for individual commands (see the documentation menu for more information on each command). We will set each of the desired commands to _yes_ on the upper part, then we will configure the individual steps. We will use the _philosopher.yml_ file below.

Note that the Abacus command is specified for peptide and protein, which will generate combined summary reports at both levels. The `reprint` option is set to true, which will generate reprint-spc.tsv (spectral count-based) and reprint-int.tsv (intensity-based) files.

```
# Philosopher pipeline configuration file.
#
# The pipeline mode automates the processing done by Philosopher and other tools. First, check
# the steps you want to execute in the commands section and change them to
# 'yes'. For each selected command, go to its section and adjust the parameters
# accordingly to your analysis.
#
# If you want to include MSFragger and TMT-Integrator into your analysis, you will
# have to download them separately, and then add their location in their 
# configuration section.
#
# Usage:
# philosopher pipeline --config <this_configuration_file> [list_of_data_set_folders]

analytics: true                                  # reports when a workspace is created for usage statistics
slackToken:                                      # specify the Slack API token (how to generate a token: https://api.slack.com/legacy/custom-integrations/legacy-tokens)
slackChannel:                                    # specify the channel name, or
slackUserID:                                     # specify a user ID for a direct message

Steps:
  Database Search: yes                           # peptide to spectrum matching with Comet or MSFragger
  Peptide Validation: yes                        # peptide assignment validation with PeptideProphet
  PTM Localization: no                           # PTM site localization with PTMProphet
  Protein Inference: yes                         # protein identification validation with ProteinProphet
  Label-Free Quantification: yes                 # precursor label-free quantification inspired by moFF
  Isobaric Quantification: no                    # isobaric labeling-based relative quantification for TMT and iTRAQ
  Bio Cluster Quantification: no                 # protein report based on Uniprot protein clusters
  FDR Filtering: yes                             # statistical filtering, validation and false discovery r ates assessment
  Individual Reports: yes                        # multi-level reporting for both narrow-searches and open-searches
  Integrated Reports: yes                        # combined analysis of LC-MS/MS results inspired by Abacus
  Integrated Isobaric Quantification: no         # integrates channel abundances from multiple isobaric-tagged samples with TMT-Integrator                        

Database Search:                                 # MSFragger 3.1 & Comet
  protein_database: /path/to/FASTA               # path to the target-decoy protein database
  decoy_tag: rev_                                # prefix tag used added to decoy sequences
  search_engine: comet                           # search engine options include "comet" and "msfragger"
  comet:                                         # Comet v2019011
    noindex: true                                # skip mzML file indexing
    param:                                       # comet parameter file (default "comet.params.txt")
    raw: mzML                                    # format of the spectra file
  msfragger:                                     # MSFragger v3.0
    path:                                        # path to MSFragger jar
    memory: 8                                    # how much memory in GB to use
    param:                                       # MSFragger parameter file
    raw: mzML                                    # spectra format
    num_threads: 0                               # 0=poll CPU to set num threads; else specify num threads directly (max 64)
    precursor_mass_lower: -50                    # lower bound of the precursor mass window
    precursor_mass_upper: 50                     # upper bound of the precursor mass window
    precursor_mass_units: 1                      # 0=Daltons, 1=ppm
    precursor_true_tolerance: 20                 # true precursor mass tolerance (window is +/- this value)
    precursor_true_units: 1                      # 0=Daltons, 1=ppm
    fragment_mass_tolerance: 20                  # fragment mass tolerance (window is +/- this value)
    fragment_mass_units: 1                       # fragment mass tolerance units (0 for Da, 1 for ppm)
    calibrate_mass: 2                            # 0=Off, 1=On, 2=On and find optimal parameters
    deisotope: 1                                 # activates deisotoping.
    isotope_error: 0/1/2                         # 0=off, 0/1/2 (standard C13 error)
    mass_offsets: 0                              # allow for additional precursor mass window shifts. Multiplexed with isotope_error. mass_offsets = 0/79.966 can be used as a restricted ‘open’ search that looks for unmodified and phosphorylated peptides (on any residue)
    precursor_mass_mode: selected                # selected or isolated
    localize_delta_mass: 0                       # this allows shifted fragment ions - fragment ions with mass increased by the calculated mass difference, to be included in scoring
    delta_mass_exclude_ranges: (-1.5,3.5)        # exclude mass range for shifted ions searching
    fragment_ion_series: b,y                     # ion series used in search
    search_enzyme_name: Trypsin                  # name of enzyme to be written to the pepXML file
    search_enzyme_cutafter: KR                   # residues after which the enzyme cuts
    search_enzyme_butnotafter: P                 # residues that the enzyme will not cut before
    num_enzyme_termini: 2                        # 2 for enzymatic, 1 for semi-enzymatic, 0 for nonspecific digestion
    allowed_missed_cleavage: 1                   # maximum value is 5
    clip_nTerm_M: 1                              # specifies the trimming of a protein N-terminal methionine as a variable modification (0 or 1)
    variable_mod_01: 15.99490 M 3                # variable modification
    variable_mod_02: 42.01060 [^ 1               # variable modification
    variable_mod_03:                             # variable modification
    variable_mod_04:                             # variable modification
    variable_mod_05:                             # variable modification
    variable_mod_06:                             # variable modification
    variable_mod_07:                             # variable modification
    allow_multiple_variable_mods_on_residue: 0   # static mods are not considered
    max_variable_mods_per_peptide: 3             # maximum of 5
    max_variable_mods_combinations: 5000         # maximum of 65534, limits number of modified peptides generated from sequence
    output_file_extension: pepXML                # file extension of output files
    output_format: pepXML                        # file format of output files (pepXML or tsv)
    output_report_topN: 1                        # reports top N PSMs per input spectrum
    output_max_expect: 50                        # suppresses reporting of PSM if top hit has expectation greater than this threshold
    report_alternative_proteins: 0               # 0=no, 1=yes
    precursor_charge: 1 4                        # assume range of potential precursor charge states. Only relevant when override_charge is set to 1
    override_charge: 0                           # 0=no, 1=yes to override existing precursor charge states with precursor_charge parameter
    digest_min_length: 7                         # minimum length of peptides to be generated during in-silico digestion
    digest_max_length: 50                        # maximum length of peptides to be generated during in-silico digestion
    digest_mass_range: 500.0 5000.0              # mass range of peptides to be generated during in-silico digestion in Daltons
    max_fragment_charge: 2                       # maximum charge state for theoretical fragments to match (1-4)
    track_zero_topN: 0                           # in addition to topN results, keep track of top results in zero bin
    zero_bin_accept_expect: 0                    # boost top zero bin entry to top if it has expect under 0.01 - set to 0 to disable
    zero_bin_mult_expect: 1                      # disabled if above passes - multiply expect of zero bin for ordering purposes (does not affect reported expect)
    add_topN_complementary: 0                    # inserts complementary ions corresponding to the top N most intense fragments in each experimental spectra
    minimum_peaks: 15                            # required minimum number of peaks in spectrum to search (default 10)
    use_topN_peaks: 100                          # pre-process experimental spectrum to only use top N peaks
    min_fragments_modelling: 2                   # minimum number of matched peaks in PSM for inclusion in statistical modeling
    min_matched_fragments: 4                     # minimum number of matched peaks for PSM to be reported
    minimum_ratio: 0.01                          # filters out all peaks in experimental spectrum less intense than this multiple of the base peak intensity
    clear_mz_range: 0.0 0.0                      # for iTRAQ/TMT type data; will clear out all peaks in the specified m/z range
    remove_precursor_peak: 0                     # remove precursor peaks from tandem mass spectra. 0=not remove; 1=remove the peak with precursor charge; 2=remove the peaks with all charge states.
    remove_precursor_range: -1.5,1.5             # m/z range in removing precursor peaks. Unit: Da.
    intensity_transform: 0                       # transform peaks intensities with sqrt root. 0=not transform; 1=transform using sqrt root.
    mass_diff_to_variable_mod: 0			           # Put mass diff as a variable modification. 0 for no; 1 for yes and change the original mass diff and the calculated mass accordingly; 2 for yes but do not change the original mass diff.
    labile_search_mode: "off"                    # type of search (nglycan, labile, or off). Off means non-labile/typical search.
    restrict_deltamass_to: all                   # Specify amino acids on which delta masses (mass offsets or search modifications) can occur. Allowed values are single letter codes (e.g. ACD), must
    diagnostic_intensity_filter: 0			         # [nglycan/labile search_mode only]. Minimum relative intensity for SUM of all detected oxonium ions to achieve for spectrum to contain diagnostic fragment evidence. Calculated relative to spectrum base peak. 0 <= value.
    Y_type_masses:                               # [nglycan/labile search_mode only]. Specify fragments of labile mods that are commonly retained on intact peptides (e.g. Y ions for glycans). Only used if 'Y' is included in fragment_ion_series.
    diagnostic_fragments:                        # [nglycan/labile search_mode only]. Specify diagnostic fragments of labile mods that appear in the low m/z region. Only used if diagnostic_intensity_filter > 0.
    add_Cterm_peptide: 0.000000                  # c-term peptide fixed modifications
    add_Cterm_protein: 0.000000                  # c-term protein fixed modifications
    add_Nterm_peptide: 0.000000                  # n-term peptide fixed modifications
    add_Nterm_protein: 0.000000                  # n-term protein fixed modifications
    add_A_alanine: 0.000000                      # alanine fixed modifications 
    add_C_cysteine: 57.021464                    # cysteine fixed modifications 
    add_D_aspartic_acid: 0.000000                # aspartic acid fixed modifications
    add_E_glutamic_acid: 0.000000                # glutamic acid fixed modifications
    add_F_phenylalanine: 0.000000                # phenylalanine fixed modifications
    add_G_glycine: 0.000000                      # glycine fixed modifications
    add_H_histidine: 0.000000                    # histidine fixed modifications
    add_I_isoleucine: 0.000000                   # isoleucine fixed modifications
    add_K_lysine: 0.000000                       # lysine fixed modifications
    add_L_leucine: 0.000000                      # leucine fixed modifications
    add_M_methionine: 0.000000                   # methionine fixed modifications
    add_N_asparagine: 0.000000                   # asparagine fixed modifications
    add_P_proline: 0.000000                      # proline fixed modifications
    add_Q_glutamine: 0.000000                    # glutamine fixed modifications
    add_R_arginine: 0.000000                     # arginine fixed modifications
    add_S_serine: 0.000000                       # serine fixed modifications
    add_T_threonine: 0.000000                    # threonine fixed modifications
    add_V_valine: 0.000000                       # valine fixed modifications
    add_W_tryptophan: 0.000000                   # tryptophan fixed modifications
    add_Y_tyrosine: 0.000000                     # tyrosine fixed modifications
  
Peptide Validation:                              # PeptideProphet v5.2
  concurrent: false                              # Concurrent execution of multiple instaces
  extension: pep.xml                              # pepXML file extension
  clevel: 0                                      # set Conservative Level in neg_stdev from the neg_mean, low numbers are less conservative, high numbers are more conservative
  accmass: true                                  # use Accurate Mass model binning
  decoyprobs: true                               # compute possible non-zero probabilities for Decoy entries on the last iteration
  enzyme: trypsin                                # enzyme used in sample (optional)
  exclude: false                                 # exclude deltaCn*, Mascot*, and Comet* results from results (default Penalize * results)
  expectscore: true                              # use expectation value as the only contributor to the f-value for modeling
  forcedistr: false                              # bypass quality control checks, report model despite bad modeling
  glyc: false                                    # enable peptide Glyco motif model
  icat: false                                    # apply ICAT model (default Autodetect ICAT)
  instrwarn: false                               # warn and continue if combined data was generated by different instrument models
  leave: false                                   # leave alone deltaCn*, Mascot*, and Comet* results from results (default Penalize * results)
  maldi: false                                   # enable MALDI mode
  masswidth: 5                                   # model mass width (default 5)
  minpeplen: 7                                   # minimum peptide length not rejected (default 7)
  minpintt: 2                                    # minimum number of NTT in a peptide used for positive pI model (default 2)
  minpiprob: 0.9                                 # minimum probability after first pass of a peptide used for positive pI model (default 0.9)
  minprob: 0.05                                  # report results with minimum probability (default 0.05)
  minrtntt: 2                                    # minimum number of NTT in a peptide used for positive RT model (default 2)
  minrtprob: 0.9                                 # minimum probability after first pass of a peptide used for positive RT model (default 0.9)
  neggamma: false                                # use Gamma distribution to model the negative hits
  noicat: false                                  # do no apply ICAT model (default Autodetect ICAT)
  nomass: false                                  # disable mass model
  nonmc: false                                   # disable NMC missed cleavage model
  nonparam: true                                 # use semi-parametric modeling, must be used in conjunction with --decoy option
  nontt: false                                   # disable NTT enzymatic termini model
  optimizefval: false                            # (SpectraST only) optimize f-value function f(dot,delta) using PCA
  phospho: false                                 # enable peptide Phospho motif model
  pi: false                                      # enable peptide pI model
  ppm: true                                      # use PPM mass error instead of Dalton for mass modeling
  zero: false                                    # report results with minimum probability 0

PTM Localization:                                # PTMProphet v6.0
  autodirect: false                              # use direct evidence when the lability is high, use in combination with LABILITY
  cions:                                         # use specified C-term ions, separate multiple ions by commas (default: y for CID, z for ETD)
  direct: false                                  # use only direct evidence for evaluating PTM site probabilities
  em: 2                                          # set EM models to 0 (no EM), 1 (Intensity EM Model Applied) or 2 (Intensity and Matched Peaks EM Models Applied)
  static: false                                  # use static fragppmtol for all PSMs instead of dynamically estimates offsets and tolerances
  fragppmtol: 15                                 # when computing PSM-specific mass_offset and mass_tolerance, use specified default +/- MS2 mz tolerance on fragment ions
  ifrags: false                                  # use internal fragments for localization
  keepold: false                                 # retain old PTMProphet results in the pepXML file
  lability: false                                # compute Lability of PTMs
  massdiffmode: false                            # use the Mass Difference and localize
  excludemassdiffmin: 0                          # Minimum mass difference excluded for MASSDIFFFMODE analysis (default=0)
  excludemassdiffmax: 0                          # Maximun mass difference excluded for MASSDIFFFMODE analysis (default=0)
  massoffset: 0                                  # adjust the massdiff by offset (0 = use default)
  maxfragz: 0                                    # limit maximum fragment charge (default: 0=precursor charge, negative values subtract from precursor charge)
  maxthreads: 4                                  # use specified number of threads for processing
  mino: 0                                        # use specified number of pseudo-counts when computing Oscore (0 = use default)
  minprob: 0                                     # use specified minimum probability to evaluate peptides
  mods:                                          # specify modifications
  nions:                                         # use specified N-term ions, separate multiple ions by commas (default: a,b for CID, c for ETD)
  nominofactor: false                            # disable MINO factor correction when MINO= is set greater than 0 (default: apply MINO factor correction)
  ppmtol: 1                                      # use specified +/- MS1 ppm tolerance on peptides which may have a slight offset depending on search parameters
  verbose: false                                 # produce Warnings to help troubleshoot potential PTM shuffling or mass difference issues

Protein Inference:                               # ProteinProphet v5.2
  accuracy: false                                # equivalent to --minprob 0
  allpeps: false                                 # consider all possible peptides in the database in the confidence model
  confem: false                                  # use the EM to compute probability given the confidence
  delude: false                                  # do NOT use peptide degeneracy information when assessing proteins
  excludezeros: false                            # exclude zero prob entries
  fpkm: false                                    # model protein FPKM values
  glyc: false                                    # highlight peptide N-glycosylation motif
  icat: false                                    # highlight peptide cysteines
  instances: false                               # use Expected Number of Ion Instances to adjust the peptide probabilities prior to NSP adjustment
  iprophet: false                                # input is from iProphet
  logprobs: false                                # use the log of the probabilities in the Confidence calculations
  maxppmdiff: 20                                 # maximum peptide mass difference in PPM (default 20)
  minprob: 0.05                                  # peptideProphet probabilty threshold (default 0.05)
  mufactor: 1                                    # fudge factor to scale MU calculation (default 1)
  nogroupwts: false                              # check peptide's Protein weight against the threshold (default: check peptide's Protein Group weight against threshold)
  nonsp: false                                   # do not use NSP model
  nooccam: false                                 # non-conservative maximum protein list
  noprotlen: false                               # do not report protein length
  normprotlen: false                             # normalize NSP using Protein Length
  protmw: false                                  # get protein mol weights
  softoccam: false                               # peptide weights are apportioned equally among proteins within each Protein Group (less conservative protein count estimate)
  unmapped: false                                # report results for UNMAPPED proteins

Label-Free Quantification:                       # Freequant
  peakTimeWindow: 0.4                            # specify the time windows for the peak (minute) (default 0.4)
  retentionTimeWindow: 3                         # specify the retention time window for xic (minute) (default 3)
  tolerance: 10                                  # m/z tolerance in ppm (default 10)

Isobaric Quantification:                         # Labelquant
  bestPSM: false                                 # select the best PSMs for protein quantification
  level: 2                                       # ms level for the quantification
  minProb: 0.7                                   # only use PSMs with a minimum probability score
  plex:                                          # number of channels
  purity: 0.5                                    # ion purity threshold (default 0.5)
  removeLow: 0.0                                 # ignore the lower 3% PSMs based on their summed abundances
  tolerance: 20                                  # m/z tolerance in ppm (default 20)
  uniqueOnly: false                              # report quantification based on only unique peptides
  brand: tmt                                     # isobaric labeling brand (tmt, itraq)

Bio Cluster Quantification:                      # BioQuant
  organismUniProtID:                             # UniProt proteome ID
  level: 0.9                                     # cluster identity level (default 0.9)

FDR Filtering:                                   # Filter
  psmFDR: 0.01                                   # psm FDR level (default 0.01)
  peptideFDR: 0.01                               # peptide FDR level (default 0.01)
  ionFDR: 0.01                                   # peptide ion FDR level (default 0.01)
  proteinFDR: 0.01                               # protein FDR level (default 0.01)
  peptideProbability: 0.7                        # top peptide probability threshold for the FDR filtering (default 0.7)
  proteinProbability: 0.5                        # protein probability threshold for the FDR filtering (not used with the razor algorithm) (default 0.5)
  peptideWeight: 1                               # threshold for defining peptide uniqueness (default 1)
  razor: false                                   # use razor peptides for protein FDR scoring
  picked: false                                  # apply the picked FDR algorithm before the protein scoring
  mapMods: false                                 # map modifications acquired by an open search
  models: false                                  # print model distribution
  sequential: false                              # alternative algorithm that estimates FDR using both filtered PSM and Protein lists

Individual Reports:                              # Report
  msstats: false                                 # create an output compatible to MSstats
  withDecoys: false                              # add decoy observations to reports
  mzID: false                                    # create a mzID output
            
Integrated Reports:                              # Abacus
  protein: true                                  # global level protein report
  peptide: true                                  # global level peptide report
  proteinProbability: 0.9                        # minimum protein probability (default 0.9)
  peptideProbability: 0.5                        # minimum peptide probability (default 0.5)
  uniqueOnly: false                              # report TMT quantification based on only unique peptides
  reprint: false                                 # create abacus reports using the Reprint format

Integrated Isobaric Quantification:              # TMT-Integrator v1.1.10
  path:                                          # path to TMT-Integrator jar
  memory: 6                                      # memory allocation, in Gb
  output:                                        # the location of output files
  channel_num: 10                                # number of channels in the multiplex (e.g. 10, 11)
  ref_tag: Bridge                                # unique tag for identifying the reference channel (Bridge sample added to each multiplex)
  groupby: -1                                    # level of data summarization(0: PSM aggregation to the gene level; 1: protein; 2: peptide sequence; 3: PTM site; -1: generate reports at all levels)
  psm_norm: false                                # perform additional retention time-based normalization at the PSM level
  outlier_removal: true                          # perform outlier removal
  prot_norm: -1                                  # normalization (0: None; 1: MD (median centering); 2: GN (median centering + variance scaling); -1: generate reports with all normalization options)
  min_pep_prob: 0.9                              # minimum PSM probability threshold (in addition to FDR-based filtering by Philosopher)
  min_purity: 0.5                                # ion purity score threshold
  min_percent: 0.05                              # remove low intensity PSMs (e.g. value of 0.05 indicates removal of PSMs with the summed TMT reporter ions intensity in the lowest 5% of all PSMs)
  unique_pep: false                              # allow PSMs with unique peptides only (if true) or unique plus razor peptides (if false), as classified by Philosopher and defined in PSM.tsv files
  unique_gene: 0                                 # additional, gene-level uniqueness filter (0: allow all PSMs; 1: remove PSMs mapping to more than one GENE with evidence of expression in the dataset; 2:remove all PSMs mapping to more than one GENE in the fasta file)
  best_psm: true                                 # keep the best PSM only (highest summed TMT intensity) among all redundant PSMs within the same LC-MS run
  prot_exclude: none                             # exclude proteins with specified tags at the beginning of the accession number (e.g. none: no exclusion; sp|,tr| : exclude protein with sp| or tr|)
  allow_overlabel: true                          # allow PSMs with TMT on S (when overlabeling on S was allowed in the database search)
  allow_unlabeled: true                          # allow PSMs without TMT tag or acetylation on the peptide n-terminus 
  mod_tag: none                                  # PTM info for generation of PTM-specific reports (none: for Global data; S[167],T[181],Y[243]: for Phospho; K[170]: for K-Acetyl)
  min_site_prob: -1                              # site localization confidence threshold (-1: for Global; 0: as determined by the search engine; above 0 (e.g. 0.75): PTMProphet probability, to be used with phosphorylation only)
  ms1_int: true                                  # use MS1 precursor ion intensity (if true) or MS2 summed TMT reporter ion intensity (if false) as part of the reference sample abundance estimation 
  top3_pep: true                                 # use top 3 most intense peptide ions as part of the reference sample abundance estimation
  print_RefInt: false                            # print individual reference sample abundance estimates for each multiplex in the final reports (in addition to the combined reference sample abundance estimate)
  add_Ref: -1                                    # add an artificial reference channel if there is no reference channel (-1: don't add the reference; 0: use summation as the reference; 1: use average as the reference; 2: use median as the reference)
  max_pep_prob_thres: 0                          # the threshold for maximum peptide probability
  min_ntt: 0                                     # minimum allowed number of enzymatic termini
  ```



## Run the pipeline

To start the pipeline, run Philosopher with the `pipeline` command, passing each of the folders containing the files we want to analyze, e.g.:

`philosopher pipeline --config philosopher.yml CONTROL_1 CONTROL_2 CONTROL_3 HDAC5_1 HDAC5_2 HDAC5_3`


Each step will be executed sequentially, and no other commands or input from the user are necessary.


## Wrapping up

The resulting .tsv tables can be uploaded to [REPRINT](https://reprint-apms.org/) for interaction scoring using SAINT or SAINTexpress and downstream visualization of the resulting interaction network.
