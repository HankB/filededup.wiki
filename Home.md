# Benefit of the MD5 hash.
## Rationale
Calculating the MD5 hash seems to keep a processor core at or near 100% utilization during execution of the program. It is possible that the usage of the hash does not benefit execution time. Points to consider include
* Hash calculation requires reading the entire file.
* Byte by byte comparison may require reading only a few bytes of the file.
* Hash need only be calculated once