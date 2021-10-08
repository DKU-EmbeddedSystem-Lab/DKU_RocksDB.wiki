## LSM Compaction policies

### 2021
* Mao, Q., Jacobs, S., Amjad, W. et al. **Comparison and evaluation of state-of-the-art LSM merge policies.** The VLDB Journal 30, 361–378 (2021). https://doi.org/10.1007/s00778-020-00638-1

* H. Lee, M. Lee & Y. I. Eom, **Partial Tiering: A Hybrid Merge Policy for Log Structured Key-Value Stores,** 2021 IEEE International Conference on Big Data and Smart Computing (BigComp), 2021, pp. 20-23, doi: 10.1109/BigComp51126.2021.00013. https://ieeexplore.ieee.org/document/9373267

* H. Lee, M. Lee & Y. I. Eom, **SFM: Mitigating Read/Write Amplification Problem of LSM-Tree-Based Key-Value Stores,** in IEEE Access, vol. 9, pp. 103153-103166, 2021, doi: 10.1109/ACCESS.2021.3098736. https://ieeexplore.ieee.org/abstract/document/9491041

* Jin, P., Li, J., & Long, H. (2021). **DLC: A New Compaction Scheme for LSM-tree with High Stability and Low Latency.** EDBT. https://openproceedings.org/2021/conf/edbt/p137.pdf

### 2020
* 

### 2019
* Q. Mao, S. Jacobs, W. Amjad, V. Hristidis, V. J. Tsotras & N. E. Young, **"Experimental Evaluation of Bounded-Depth LSM Merge Policies,"** 2019 IEEE International Conference on Big Data (Big Data), 2019, pp. 523-532, doi: 10.1109/BigData47090.2019.9006240. https://ieeexplore.ieee.org/document/9006240

### 2017
* P. Raju, R. Kadekodi, V. Chidambaram, and I. Abraham. **PebblesDB: Building Key-Value Stores using Fragmented Log-Structured Merge Trees**, In ACM SOSP, 2017, https://www.cs.utexas.edu/~vijay/papers/sosp17-pebblesdb.pdf

## LSM Read/Write performance optimization

### 2021

* Zhong W., Chen C., Wu X., & Jiang S. (2021, July). **REMIX: Efficient Range Query for LSM-trees.** In 2021 {USENIX} File and Storage Technologies ({USENIX}{FAST} 21) (pp. 51-64). https://www.usenix.org/system/files/fast21-zhong.pdf

* Li Y., Liu Z., Lee P., Wu J., Xu Y., Wu Y., Tang L., Liu Q., & Cui Q. (2021, July). **Differentiated Key-Value Storage Management for Balanced I/O Performance.** In 2021 {USENIX} Annual Technical Conference ({USENIX}{ATC} 21) (pp. 673-687). https://www.usenix.org/system/files/atc21-li-yongkun.pdf

* Y. Gao, P. Xie, W. Hua, M. Lv & P. Li, **Improve the Performance of LSM-Tree Based Key-Value via Multiple Immutable MemTables,** 2021 IEEE 12th International Conference on Software Engineering and Service Science (ICSESS), 2021, pp. 223-227. https://ieeexplore.ieee.org/document/952217

* S. Kim & Y. Son, **Optimizing Key-Value Stores for Flash-Based SSDs via Key Reshaping,** in IEEE Access, vol. 9, pp. 115135-115144, 2021. https://ieeexplore.ieee.org/abstract/document/9514909

### 2020
* J. Im, J. Bae, C. Chung, Arvind, and S. Lee, **PinK: High-speed in-storage key-value store with bounded tails**, In USENIX ATC, 2020. https://www.usenix.org/system/files/atc20-im_0.pdf

### 2019
* O. Balmau, F. Dinu, W. Zwaenepoel, K. Gupta, R. Chandhiramoorthi, and D. Didona, **SILK: Preventing latency spikes in log-structured merge key-value stores**, In USENIX ATC, 2019. https://www.usenix.org/system/files/atc19-balmau.pdf


### 2016
* Lu L., Pillai T., Arpaci-Dusseau A. C., & Arpaci-Dusseau R. H. (2016, Feb). **WiscKey: Separating Keys from Values in SSD-Conscious Storage.** In 2016 {USENIX} File and Storage Technologies ({USENIX}{FAST} 16) (pp. 133-148). https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf


## Survey papers
### 2021
* Dong S., Kryczka A., & Jin Y., Aiyer A. (2021, Feb). **Evolution of Development Priorities in Key-value Stores Serving Large-scale Applications: The RocksDB Experience** In 2021 {USENIX} File and Storage Technologies ({USENIX}{FAST} 21) (pp. 33-49). https://www.usenix.org/system/files/fast21-dong.pdf

### 2020
* Cao Z., Dong S., Vemuri S., & Du D. (2020, Feb). **Characterizing, modeling, and benchmarking RocksDB key-value workloads at Facebook.** In 2020 {USENIX} File and Storage Technologies ({USENIX}{FAST} 20) (pp. 209-223) https://www.usenix.org/system/files/fast20-cao_zhichao.pdf

### 2019
* Luo, Chen & M. Carey. **LSM-based storage techniques: a survey.** The VLDB Journal 29 (2019): 393-418. https://www.semanticscholar.org/paper/LSM-based-storage-techniques%3A-a-survey-Luo-Carey/d900fecdbb3a02df289cf497ede48bedea3ad497

## Distributed and local KV stores

* **Bigtable**, Chang F., Dean J., Ghemawat S., Hsieh W., Wallach D., Burrows M., Chandra T., Fikes A., & Gruber R. (2016, Nov) **Bigtable: A Distributed Storage System for Structured Data.** In 2021 {USENIX} Operating Systems Design and Implementation ({USENIX}{OSDI} 06) (pp. 205–218). https://static.googleusercontent.com/media/research.google.com/ko//archive/bigtable-osdi06.pdf

* **Cassandra**, Lakshman A., & Malik P. **Cassandra – A Decentralized Structured Storage System.** In The 3rd ACM SIGOPS International Workshop on Large Scale Distributed Systems and Middleware, Big Sky Resort, Montana, Oct 2009. https://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf

* **PNUTS**, Cooper B., Ramakrishnan R., Srivastava U., Silberstein A., Bohannon P., Jacobsen H., Puz N., Weaver D., & Yerneni R. **PNUTS: Yahoo!s Hosted Data Serving Platform.** In Proceedings of the VLDB Endowment (PVLDB 2008), Auckland, New Zealand, August 2008. https://sites.cs.ucsb.edu/~agrawal/fall2009/PNUTS.pdf

* **HBase**, Harter T., Borthakur D., Dong S., Aiyer A., Tang L., Arpaci-Dusseau A. C., & Arpaci-Dusseau R. H. (2014, Feb). **Analysis of HDFS Under HBase: A Facebook Messages Case Study.** In 2014 {USENIX} File and Storage Technologies ({USENIX}{FAST} 14) (pp. 199-212). https://www.usenix.org/system/files/conference/fast14/fast14-paper_harter.pdf

* **Dynamo**, G. DeCandia, D. Hastorun, M. Jampani, G. Kakulapati, A. Lakshman, A. Pilchin, S. Sivasubramanian, P. Vosshall, and W. Vogels. **Dynamo: Amazon’s highly available key-value store** In ACM SOSP, 2007. https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf

* **DocumentDB**, D. Shukla, S. Thota, K. Raman, M. Gajendran, A. Shah, S. Ziuzin, K. Sundaram, M. G. Guajardo, A. Wawrzyniak, S. Boshra, R. Ferreira, M. Nassar, M. Koltachev, J. Huang, S. Sengupta, J. Levandoski, and D. Lomet. **Schema-agnostic indexing with Azure DocumentDB** In VLDB, 2015. https://www.vldb.org/pvldb/vol8/p1668-shukla.pdf

* **RocksDB**, https://rocksdb.org/
* **Riak**, https://docs.riak.com/riak/kv/latest/index.html
* **LevelDB**, S. Ghemawat and J. Dean. **A fast key-value storage library written at Google**, https://github.com/google/leveldb
* **HBase**, https://hbase.apache.org/