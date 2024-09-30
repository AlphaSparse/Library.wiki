# Briefs
AlphaSparseLib provides a series of formats that widely used in various applications, including CSR, COO, CSC, BSR, etc. 
The formats are defined in file [spmat.h](https://github.com/ALSparse/ALSparse/blob/master/include/alphasparse/spmat.h) and corresponding operations can be find in directory "include/alphasparse/format".
We show the way to customize your formats in this page. 
# Format definitions
为简化kernel接口的复杂性，我们以宏定义的方式将矩阵结构与数据类型进行了融合，根据不同的数据类型在kernel中对矩阵结构进行展开，如#define ALPHA_SPMAT_CSR spmat_csr_s_t，将统一的CSR结构展开为具体的float数据类型的矩阵结构，spmat_csr_s_t结构体则需要具体定义。为兼容不同计算平台的数据存储要求，spmat_csr_s_t
# Format opeartions
## Definitions
## Implementation