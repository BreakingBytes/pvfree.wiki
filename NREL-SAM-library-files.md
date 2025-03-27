Files are sourced from [NREL SAM libraries](https://github.com/NREL/SAM/tree/develop/deploy)

| version | count | SHA | notes |
|---------|-------|-----|-------|
|2018.11.11.r2|7214|bc0b83f|source flag and year appended to Name|
|2018.11.11.r3|3264|aa60bc3|added CEC_Date and CEC_Type, not released|
|2018.11.11.r4|3264|aa60bc3|no chnages, not released|
|2020.2.29_Release|3412|6098919|ssc 327 release|
|2020.2.29.r1.ssc.238|  |       |               |
|2020.2.29.r2.ssc.240|  |       |               |
|2020.2.29.r2.ssc240|  |       |               |
|2020.2.29.r3.ssc.242|  |       |               |

# Upload Failed
Manually correcting bad characters. Check the `pvfree.log` file using Azure SSH client in the portal. Use `grep Failed pvfree.log -C 1` to find upload failures. Then manually edit the bad entries in the original file and upload again.