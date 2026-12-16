# 大學生期末成績與被當率預測

人工智慧導論期末專題。本專題以 Python 與 Scikit-learn 建立決策樹（Decision Tree）分類模型，透過期中考成績、缺課次數與每週讀書時數，在學期中提前預測學生期末是否及格與對應機率。

## 專題動機

傳統成績評量多在學期末才揭曉是否及格，學生與授課教師往往錯過補救時機。本專題以可解釋性高的決策樹呈現分類規則，協助快速辨識需優先關懷的高風險學生。

## 實作流程

```text
建立模擬資料（250 筆） -> 切分訓練集 / 測試集（80% / 20%） -> 訓練決策樹（max_depth=3） -> 評估報表、決策樹圖與個案機率預測
```

## 資料與模型設計

### 資料欄位說明

| 欄位名稱 | 角色 | 說明 |
| :--- | :--- | :--- |
| `midterm_score` | 特徵 | 期中考成績（30 至 99 分） |
| `absences_count` | 特徵 | 缺課次數（0 至 9 次） |
| `weekly_study_hours` | 特徵 | 每週自主讀書時數（1 至 14 小時） |
| `pass_or_fail` | 目標 | `0` 代表不及格，`1` 代表及格 |

### 模型輸出內容

- **分類評估報表**：透過 `classification_report` 檢視不及格（`0`）與及格（`1`）兩類的 `precision`、`recall` 與 `f1-score`。
- **決策樹視覺化**：以 `plot_tree` 繪製深度上限為 3 的樹狀規則圖，直觀呈現關鍵門檻與分支邏輯。
- **個案風險預測**：輸入單一學生資料（範例為期中 48 分、缺課 6 次、每週讀書 2 小時），同時輸出分類結果與 `predict_proba` 機率。

## 環境與執行方式

### 使用工具

- Python 3 / Google Colab
- NumPy、Pandas
- Scikit-learn（`train_test_split`、`DecisionTreeClassifier`、`classification_report`、`plot_tree`）
- Matplotlib

### 專案檔案

- `student_grade_prediction.ipynb`：完整筆記本，含專題簡介、模型訓練、評估報表、決策樹圖表、個案預測與結果限制說明。

### 快速執行

1. 點開 `student_grade_prediction.ipynb`，點擊頁面上方的 **Open in Colab**。
2. 點選上方選單的 **執行階段** -> **全部執行**，即可重現評估報表、決策樹圖表與個案機率結果。

## 資料限制

目前程式使用 `np.random.seed(42)` 產生的 250 筆模擬資料，用來驗證建模、評估與推論流程；若要導入實際課程預警，需替換為去識別化的真實修課紀錄並重新驗證。
