Welcome to the PolyLine wiki!
1 用所有HiFi reads和_1比较 minimap2 得到bam，分染色体
2 根据bam与_1运行clair3得到分染色体的vcf
3 用所有ONT reads和_1比较 得到bam
4 使用HapCUT2 phase 根据vcf和ont的bam得到新的hap；用whatshap hapcut2vcf得到vcf
5 使用whatshap phase 根据第4步vcf  第2步vcf 第一步bam得到最终phase结果
