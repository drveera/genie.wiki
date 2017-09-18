
Not everything listed here. I'll update this as soon as possible.

| No. | Tables       | Columns       | Values                                                                       | Description | Example query       | Notes |
|-----|--------------|---------------|------------------------------------------------------------------------------|-------------|---------------------|-------|
| 1   | exacnonpsych | ExAC_AF       | 0-1                                                                          |             | ExAC_AF > 0.01      |       |
|     |              | ExAC_AF_AFR   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_AMR   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_Adj   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_EAS   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_FIN   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_NFE   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_OTH   | 0-1                                                                          |             |                     |       |
|     |              | ExAC_AF_SAS   | 0-1                                                                          |             |                     |       |
|     |              | ExACpLI       |                                                                              |             |                     |       |
|     |              |               |                                                                              |             |                     |       |
| 2   | polysift     | SIFT          | deleterious, deleterious_low_confidence, tolerated, tolerated_low_confidence |             | SIFT=="deleterious" |       |
|     |              | PolyPhen      | benign, possibly_damaging, probably_damaging, unknown                        |             | PolyPhen=="benign"  |       |
|     |              |               |                                                                              |             |                     |       |
| 3   | loftool      | LoFtool       | numeric                                                                      |             | LoFtool>0.30        |       |
|     |              |               |                                                                              |             |                     |       |
| 4   | basic        | AF            | 0-1                                                                          |             | AF>0.01; is.na(AF)  |       |
|     |              | MAX_AF        | 0-1                                                                          |             |                     |       |
|     |              | AFR_AF        | 0-1                                                                          |             |                     |       |
|     |              | AMR_AF        | 0-1                                                                          |             |                     |       |
|     |              | EAS_AF        | 0-1                                                                          |             |                     |       |
|     |              | EUR_AF        | 0-1                                                                          |             |                     |       |
|     |              | SAS_AF        | 0-1                                                                          |             |                     |       |
|     |              | AA_AF         | 0-1                                                                          |             |                     |       |
|     |              | EA_AF         | 0-1                                                                          |             |                     |       |
|     |              | gnomAD_AF     | 0-1                                                                          |             |                     |       |
|     |              | gnomAD_AFR_AF | 0-1                                                                          |             |                     |       |
|     |              | gnomAD_AMR_AF | 0-1                                                                          |             |                     |       |
|     |              | gnomAD_EAS_AF | 0-1                                                                          |             |                     |       |
|     |              | etc...        | 0-1                                                                          |             |                     |       |