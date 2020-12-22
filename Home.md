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
第n個波段和全部波段分別計算相關性，最後加總作為第n個波段的優先度分數，其他波段以此類推，最後排序這個優先度分數  
如果要10個波段，就取排序以後前10高的波段  
而前2者與CEM_BDM的差別是，CEM_BDM不和自己波段計算相關性，因為和自己的相關性一定很高，計算並沒有意義  

## BS_STD, BS_Corrcoef, BS_Entropy
這3個波段選擇方法是把每個波段分別去算STD, Corrcoef, Entropy後排序  
特色是選出的波段經常會集中，因此效果通常不好  

## BS_minV_BP, BS_maxV_BP
這2個波段選擇方法是把每個波段分別去算最小和最大方差，計算方差的公式要去看論文  
根據計算出的方差V(b<sub>l</sub>)對所有波段進行優先度排序，越小代表該波段越重要  
而BP是band-priority(波段優先度)的縮寫

## BS_SF_CTBS, BS_SB_CTBS
<b>CTBS原理待補</b>  
SF和SB是基於波段選擇方法CTBS進一步開發，當頻帶子集Ω<sub>BS</sub>每次增加一個波段來計算稱為**順序向前**(SF, sequential forward)  
而每次減少一個波段則稱為**順序向後**(SB, sequential backward)  

## uniform_BS
有點像是聲音訊號採樣的方式，每隔幾個波段就取1個，那這個方法已假設波段常態分布，等距採樣不會失去太多資訊  

## SF_TCIMBS, SB_TCIMBS
簡單的說TCIMF就是OSP+CEM，先利用不感興趣點(no_d)消除不感興趣的部分，再利用感興趣點(d)做提升  
CTBS和TCIMFBS的公式，其實就多一個const matrix和U而已  
SF和SB的差異去看上面  