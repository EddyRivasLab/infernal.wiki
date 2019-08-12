- Requested by James Allen at EBI via email to infernal@janelia.hhmi.org on Sept 10, 2015:
  o Add target accession (and possibly name) as tabular field(s) in cmsearch/cmscan --verbose output (previously this was Infernal github issue#1)
- Requested by Franz Lang:
  o have cmbuild automatically name alignments if there is a multi-stk file without name annotation, with option: `Error: Oops. Wait. I need name annotation on each alignment in a multi MSA file;`; easiest fix may be to add option to `esl-alimanip` to name alignments in a file, and possibly auto-name.
- Items added by developers:
  o `cmbuild --ereset <x>` set eff_nseq to value <y> that makes ere equal <x>, <y> *can* be > number of seqs in alignment
  o `cmbuild` should detect fragments and not use terminal deletes for those paths when amassing counts prior to parameterization; basepairs will have to be marginalized