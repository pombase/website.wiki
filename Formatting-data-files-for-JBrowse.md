### BED / TabixBED
```
sort -k1,1 -k2,2n -k3,3n  ../Bitton_IBP_24709818/BranchPoint_v2.bed > BranchPoint_v2.sorted.bed
bgzip BranchPoint_v2.sorted.bed
tabix -p bed BranchPoint_v2.sorted.bed.gz
```