# 如何使用
```bash
pip install git+https://github.com/ek2061/hsipl_tools
```

# 波段選擇方法
```python
from hsipl_tools import band_selection as bs
```
## CEM_BCC, CEM_BCM, CEM_BDM
這3個波段選擇方法非常相似，都是計算波段之間的相關性來排序波段重要性，計算相關性的公式要去看論文  
簡單的說就是第1個波段和全部波段分別計算相關性，最後加總作為第1個波段的分數，其他波段以此類推，最後排序這個分數  
如果要10個波段，就取排序以後前10高的波段  
而前2者與CEM_BDM的差別是，CEM_BDM不和自己波段計算相關性，因為和自己的相關性一定很高，計算並沒有意義  

## BS_STD, BS_Corrcoef, BS_Entropy
這3個波段選擇方法是把每個波段分別去算STD, Corrcoef, Entropy後排序  
特色是選出的波段經常會集中，因此效果通常不好  

## BS_minV_BP, BS_maxV_BP
這2個波段選擇方法是把每個波段分別去算最小和最大方差，計算方差的公式要去看論文 
根據計算出的方差V(b<sub>l</sub>)對所有波段進行優先度排序，越小代表該波段越重要  